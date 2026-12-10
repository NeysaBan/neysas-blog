---
title: "如何让笨拙的torch fx捕捉到你的模型图"
date: "2024-01-19"
author: "NeysaBan"
category: "量化"
tags:
 - pytorch
 - 量化
readTime: "12分钟"
---

- ✨**Ref**

  - [PyTorch 1.10 Quantization 文档](https://pytorch.org/docs/1.10/torch.quantization.html)
  - [深入理解 TORCH.FX 模块](https://zhuanlan.zhihu.com/p/625690498)
  - [pytorch2.0目前值得更新吗? - 知乎](https://www.zhihu.com/question/596483796/answer/3125767007)

> 📌 **Motivation**：在实习期间进行模型量化时，原部署平台为 Orin（使用 TensorRT 量化）；后续需要迁移到地平线征程平台，工具链基于 `torch.fx`，因此调研了如何将 `torch.fx` 应用到现有模型中。

## 1. torch.fx与trt的量化对比

| 对比项 | torch.fx (PyTorch 1.10) | TensorRT | PyTorch 2.x |
| --- | --- | --- | --- |
| 支持的后端 | both CPU & CUDA | CUDA | /(代表和1.10相同) |
| 量化模式 | 静态量化、动态量化（但qat仅支持静态量化） | 静态、动态 | / |
| 对称/非对称量化 | `torch.qscheme` — 支持类型：`per_tensor_affine`(非对称)、`per_channel_affine`(非对称)、`per_tensor_symmetric`(对称)、`per_channel_symmetric`(对称) | 只有对称量化 | / |
| per-channel/per-tensor量化 | activation：通常为 per-tensor（支持非对称/对称）；weight：conv 和 linear 算子支持 per-channel，其他一般为 per-tensor | activation：per-tensor；weight：conv、deconv、fc、matmul(需要矩阵2D，且第二个input恒定）支持 per-channel | / |
| 选择scale和zero point的方式 | HistogramObserver、MinMaxObserver、MovingAverageMinMaxObserver、MovingAveragePerChannelMinMaxObserver、NoopObserver、ObserverBase、PerChannelMinMaxObserver、RecordingObserver | pytorch_quantization/calib下：Max、Histogram | / |
| 支持的数据类型 | INT8, UINT8, INT32 | FP32, FP16, INT8, INT32, UINT8, BOOL | INT8, UINT8, INT32, FP16 |
| qat流程 | PyTorch1.10模型没跑通(onnx导出报错)。PyTorch1.12流程：1.prepare_qat_fx(qconfig/prepare_custom_config_dict/backend_config_dict) 2.train 3.convert_fx | (yolov5) 1.qdq算子插入 2.calibrate 3.finetune | / |
| 算子支持情况 | [PyTorch 1.10文档](https://pytorch.org/docs/1.10/quantization-support.html)，ConvTranspose可通过修改底层代码强制支持 | Conv, ConvTranspose, Linear, LSTM, LSTMCell, AvgPool, AdaptiveAvgPool | [PyTorch 2.1文档](https://pytorch.org/docs/2.1/quantization.html) |

**结论：**
- 手动实现的代码量：torch.fx相对较少
- `torch.fx` 的符号追踪默认将内置 `torch.nn` 模块视作叶子节点，深入追踪自定义 `nn.Module` 内部的 `torch.*` 算子与 `Proxy` 操作：
  - 非 Tensor 逻辑或不支持追踪的函数需要用 `@torch.fx.wrap` 包起来
  - 仅使用 `torch.fx` 符号追踪时，不支持依赖张量值的动态数据流（如 `if-else`）
- 版本问题：当时 AI 平台上使用的是 PyTorch 1.10，该版本的 `torch.fx` 尚不成熟，符号追踪方式有很多限制；PyTorch 2.0 推出的 `torch.dynamo` 支持基于字节码的动态捕获与图切分，兼容性好很多
- 支持的数据类型：`torch.fx` 本身只是图变换工具，但 PyTorch 1.10 的 FX 量化流程主要面向 INT8/UINT8，不支持直接做 FP16 量化推理
- scale 的确定方式：Observer 类型上 `torch.fx` 更丰富。之所以只有 Conv/Linear 等算子的 weight 支持 per-channel，是因为底层量化 kernel（如 `qnnpack`、`fbgemm`）需要将通道级 scale 高效折叠进线性计算中；普通算子或 activation 若使用 per-channel，会带来额外的重缩放开销或缺乏对应 kernel 支持

## 2. 为什么torch.fx捕捉模型图总是出错

推荐阅读：[**pytorch2.0目前值得更新吗?**](https://www.zhihu.com/question/596483796/answer/3125767007)

想要使用torch.fx量化，就必须经过torch.nn的动态图转换成fx静态图的过程，然而，在转换这个过程中，总是出错。事实上，主要是因为torch.fx底层是笨拙的符号追踪。

在追踪图的问题上，根据推荐阅读的内容，主要有以下三种难题：

1. 使用了条件判断
2. 计算与变量形状相关
3. 调用了其它包（比如 numpy、scipy）、调用了其它语言的扩展（比如 Rust、C++）

而追踪的方法及分析如下：

| 对比项 | 符号追踪 | 即时追踪 | 动态捕获 |
| --- | --- | --- | --- |
| 工具 | `torch.fx`（得到的是 fx 图） | `torch.jit.trace`（得到的是 `traced.graph`） | `torch.dynamo`（得到一个或多个 fx 子图） |
| 原理 | 假定函数的参数都是 `torch.Tensor` 类型（只是将它作为一个抽象的整体，而不确定它的 shape、dtype、device、requires_grad），使用 `Proxy` 变量作为输入（假设为 `x`），记录在输入参数上执行的各种操作 | 在代码跑起来的时候，根据第一个真实的输入数据进行追踪，并且会追踪预定义算子的调用 | 在代码跑起来的时候，通过 Python 解释器提供的 Frame Evaluation API 劫持函数执行，分析字节码并从中提取计算图、设置守卫条件（guards） |
| 计算图难题上的表现 | 1. error 2. error 3. silent failure | 1. error 2. error 3. silent failure | 遇到无法入图的分支或外部调用时通过 **Graph Break** 切分出多个子图并回退到 Python 执行，从而避免直接报错（但做整图量化时仍需注意连通性） |

## 3. torch.fx图捕获可行方法

1. 模型修改
    - demo
        
        ```python
        import torch  
        import torch.nn as nn  
        import torch.optim as optim

        from torch.quantization import quantize_fx
          

        input_size = 784  
        hidden_size = 500  
        output_size = 10  
        num_epochs = 5  
        batch_size = 100  
        learning_rate = 0.001  
          
          
        x = torch.randn(batch_size, input_size)  
        y = torch.randint(0, output_size, (batch_size,))  

        @torch.fx.wrap
        def wrap_kwargs(kwargs_dict):
            if 'iter' in kwargs_dict:
                pass

        @torch.fx.wrap
        def wrap_x(x):
            for idx in range(x.shape[1]):
                print(idx)
                break
         
        class Net(nn.Module):  
            def __init__(self, input_size, hidden_size, output_size):  
                super(Net, self).__init__()  
                self.fc1 = nn.Linear(input_size, hidden_size)  
                self.relu = nn.ReLU()  
                self.fc2 = nn.Linear(hidden_size, output_size)
            
            def run_train_branch(self):
                pass
            def run_eval_branch(self):
                pass
            
            ## general forward（在 torch.fx 下会触发以下 3 类报错）
            def forward(self, x, **kwargs):
        
                t = kwargs['iter']
                
                ## --------------------- 1. -----------------
                ## Error: Proxy object cannot be iterated. This can be attempted when the Proxy is used in a loop or as a *args or **kwargs function argument. See the torch.fx docs on pytorch.org for a more detailed explanation of what types of control flow can be traced, and check out the Proxy docstring for help troubleshooting Proxy iteration errors
                if 'iter' in kwargs:
                    pass
        
                ## --------------------- 2. -----------------
                ## TypeError: 'Proxy' object cannot be interpreted as an integer
                for idx in range(x.shape[1]):
                    print(idx)
                    break
                
        
                ## --------------------- 3. -----------------
                ## torch.fx.proxy.TraceError: symbolically traced variables cannot be used as inputs to control flow
                if x.sum() > 0:
                    self.run_train_branch()
                else:
                    self.run_eval_branch()
                
        
                out = self.fc1(x)  
                out = self.relu(out)
                out = self.fc2(out)
                return out
            
            # ## using fx（改写后的可追踪 forward）
            # def forward(self, x, kwargs_dict):
        
            #     ## --------------------- 1. -----------------
            #     # if 'iter' in kwargs:
            #     #     pass
                
            #     ## 1.1 factor out the untraceable logic into a top-level function and use fx.wrap on it
            #     wrap_kwargs(kwargs_dict)
        
            #     ## 1.2 read the dict statically
            #     print(kwargs_dict['iter'])
                
            #     ## 1.3 However, if you want to use the contents of the dictionary iteration in the next code, you must explicitly show these in the function parameters.
            #     ## example: kwargs_dict = {'iter': 
            #                                       {'a': xxx, 
            #                                        'b': xxx}
            #                                }
            #    ##           forward(self, x, kwargs_dict)   -> forward(self, x, a, b) 
        
            #     ## --------------------- 2. -----------------
            #     ## factor out the untraceable logic into a top-level function and use fx.wrap on it
            #     wrap_x(x)
                
        
            #     ## --------------------- 3. -----------------
            #     ## retain a fixed logic of the control flow.
            #     self.run_train_branch()
                
        
            #     out = self.fc1(x)
            #     out = self.relu(out)
            #     out = self.fc2(out)
            #     return out
          
        model = Net(input_size, hidden_size, output_size)

        #------------ new load model param -----------
        # net = torch.load(cfg.model_path, map_location=torch.device('cuda'))
        # model.load_state_dict(net['state_dict'])
        #--------------------- end -------------------

        #------------------ fx qconfig & prepare------------------
        qconfig_dict={"":torch.quantization.get_default_qat_qconfig('qnnpack')} 
        model = quantize_fx.prepare_qat_fx(model, qconfig_dict)
        #-------------------------- end --------------------------

        criterion = nn.CrossEntropyLoss()  
        optimizer = optim.SGD(model.parameters(), lr=learning_rate)  
          

        for epoch in range(num_epochs):  
              
            # 若使用上面注释的 FX 版本 forward，需传入 kwargs_dict：outputs = model(x, {'iter': epoch})
            outputs = model(x, iter=epoch)
            loss = criterion(outputs, y)  
              
              
            optimizer.zero_grad()  
            loss.backward()  
            optimizer.step()  
              
            if (epoch+1) % 1 == 0:  
                print ('Epoch [{}/{}], Loss: {:.4f}'.format(epoch+1, num_epochs, loss.item()))

        #------------------ fx convert & export ------------------
        model_quantized=quantize_fx.convert_fx(model)
        torch.save(model_quantized.state_dict(), 'fx_model.pth')
        #-------------------------- end --------------------------
        ```
        
    - 前后模型结构对比
        
        ```python
        ## before
        Net(
          (fc1): Linear(in_features=784, out_features=500, bias=True)
          (relu): ReLU()
          (fc2): Linear(in_features=500, out_features=10, bias=True)
        )

        ## after
        print(model)
        GraphModule(
          (x_activation_post_process_0): FusedMovingAvgObsFakeQuantize(
            fake_quant_enabled=tensor([1]), observer_enabled=tensor([1]), scale=tensor([1.]), zero_point=tensor([0], dtype=torch.int32), dtype=torch.quint8, quant_min=0, quant_max=255, qscheme=torch.per_tensor_affine, reduce_range=False
            (activation_post_process): MovingAverageMinMaxObserver(min_val=inf, max_val=-inf)
          )
          (fc1): LinearReLU(
            in_features=784, out_features=500, bias=True
            (weight_fake_quant): FusedMovingAvgObsFakeQuantize(
              fake_quant_enabled=tensor([1]), observer_enabled=tensor([1]), scale=tensor([1.]), zero_point=tensor([0], dtype=torch.int32), dtype=torch.qint8, quant_min=-128, quant_max=127, qscheme=torch.per_tensor_symmetric, reduce_range=False
              (activation_post_process): MovingAverageMinMaxObserver(min_val=inf, max_val=-inf)
            )
          )
          (fc1_activation_post_process_0): FusedMovingAvgObsFakeQuantize(
            fake_quant_enabled=tensor([1]), observer_enabled=tensor([1]), scale=tensor([1.]), zero_point=tensor([0], dtype=torch.int32), dtype=torch.quint8, quant_min=0, quant_max=255, qscheme=torch.per_tensor_affine, reduce_range=False
            (activation_post_process): MovingAverageMinMaxObserver(min_val=inf, max_val=-inf)
          )
          (fc2): Linear(
            in_features=500, out_features=10, bias=True
            (weight_fake_quant): FusedMovingAvgObsFakeQuantize(
              fake_quant_enabled=tensor([1]), observer_enabled=tensor([1]), scale=tensor([1.]), zero_point=tensor([0], dtype=torch.int32), dtype=torch.qint8, quant_min=-128, quant_max=127, qscheme=torch.per_tensor_symmetric, reduce_range=False
              (activation_post_process): MovingAverageMinMaxObserver(min_val=inf, max_val=-inf)
            )
          )
          (fc2_activation_post_process_0): FusedMovingAvgObsFakeQuantize(
            fake_quant_enabled=tensor([1]), observer_enabled=tensor([1]), scale=tensor([1.]), zero_point=tensor([0], dtype=torch.int32), dtype=torch.quint8, quant_min=0, quant_max=255, qscheme=torch.per_tensor_affine, reduce_range=False
            (activation_post_process): MovingAverageMinMaxObserver(min_val=inf, max_val=-inf)
          )
        )

        torch.fx._symbolic_trace.wrap("__main___wrap_kwargs")
        torch.fx._symbolic_trace.wrap("__main___wrap_x")

        def forward(self, x, kwargs_dict):
            x_activation_post_process_0 = self.x_activation_post_process_0(x)
            wrap_kwargs = __main___wrap_kwargs(kwargs_dict)
            getitem = kwargs_dict['iter'];  kwargs_dict = None
            wrap_x = __main___wrap_x(x);  x = None
            fc1 = self.fc1(x_activation_post_process_0);  x_activation_post_process_0 = None
            fc1_activation_post_process_0 = self.fc1_activation_post_process_0(fc1);  fc1 = None
            fc2 = self.fc2(fc1_activation_post_process_0);  fc1_activation_post_process_0 = None
            fc2_activation_post_process_0 = self.fc2_activation_post_process_0(fc2);  fc2 = None
            return fc2_activation_post_process_0
        ```
        
2. `mmrazor`：不可行，这个方案主要也是把不可追踪的函数包装起来，依然需要自己把可追踪和不可追踪的逻辑拆分开
3. 地平线 docker：内部同样对 `torch.fx` 做了封装，但对于 `**kwargs` 这类动态传参依然需要手动调整模型接口（未做进一步源码调研）
4. `torch.dynamo`：通过 `torch.dynamo` 捕获 FX 图再接入后续量化流程（PyTorch 2.1+ 已逐步演进为 `torch.export` + PT2E 量化），但前提是需要将 PyTorch 版本升级到 2.0 以上

**小结**：在 PyTorch 1.10 及地平线工具链环境下，应该采用第 1 种方式：
- 重构模型 `forward`（去掉 `**kwargs`、固定推理分支）
- 将非计算图逻辑用 `@torch.fx.wrap` 抽离
即可顺利完成 `prepare_qat_fx` 与 `convert_fx` 转换。
