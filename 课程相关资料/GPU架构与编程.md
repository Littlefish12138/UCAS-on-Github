# 指定课程相关

与某门指定课程相关的作业、实验、大作业与笔记。

> 共 39 个仓库 · 信息最后更新：2026-11-24

## GPU架构与编程

| 仓库 | 发布时间 | 最后更新 | 仓库描述 |
|---|---|---|---|
| [zijianzhang30/ucas-gpu-mnist-cuda-inference](https://github.com/zijianzhang30/ucas-gpu-mnist-cuda-inference) | 2026-10-08 09:37 | 2026-10-10 10:26 | — |
| [PumpkinGrea/metax-demo](https://github.com/PumpkinGrea/metax-demo) | 2026-05-08 10:12 | 2026-05-08 10:13 | 2025秋季国科大《GPU架构与编程》课程；- 这份代码基于 CUDA 完成了一个仿 LeNet-5 结构的脉冲卷积神经网络（SCNN）推理流程，用于 FashionMNIST 数据集分类，整体包含 CUDA 错误处理、核心计算核函数（卷积、最大池化、全连接、IF 脉冲神经元、输出累加）、数据与参数加载、推理主逻辑及主函数六大模块；其核心算法是通过 T=8 个时间步的循环，让每个神经元的膜电位跨时间步累积输入信号，达到阈值则发放脉冲并重置膜电位，同时对全连接层输出进行多时间步累加平均后得到分类结果，最终在测试平台的 |
| [l1x2h3/cuda-gpt](https://github.com/l1x2h3/cuda-gpt) | 2026-01-27 14:19 | 2026-01-27 14:20 | 国科大2025《GPU架构与编程》并行二等奖获奖代码 |
| [Zymonody7/gpu_course_work1](https://github.com/Zymonody7/gpu_course_work1) | 2026-01-15 13:16 | 2026-01-16 23:43 | 2025年秋季国科大《GPU架构与编程》作业一；- 定位 ：Fashion-MNIST 上的脉冲卷积网络 SCNN 训练与 CUDA 推理示例。 |
| [Zymonody7/musa_inference](https://github.com/Zymonody7/musa_inference) | 2026-01-14 13:16 | 2026-01-16 23:43 | 2025年秋季国科大《GPU架构与编程》作业二；本项目是一个极简的大模型推理服务模板，旨在帮助您快速构建一个可以通过API调用的推理服务器。 |
| [junhaoguo809-crypto/GPU_schoolwork](https://github.com/junhaoguo809-crypto/GPU_schoolwork) | 2026-01-16 22:16 | 2026-01-16 22:44 | 2025年秋季国科大《GPU架构与编程》作业开源 |
| [MoveCloudROY/csnn-cuda](https://github.com/MoveCloudROY/csnn-cuda) | 2025-11-21 02:54 | 2026-01-16 22:35 | 2025年秋季国科大《GPU架构与编程》作业一；项目链接，权重见Release |
| [RichardoKang/UCAS_GPU_Homework_1](https://github.com/RichardoKang/UCAS_GPU_Homework_1) | 2026-01-16 19:40 | 2026-01-16 19:47 | 2025年秋季国科大《GPU架构与编程》- 大作业 1 |
| [xjn-La-La-land/ucas-gpu-proj1](https://github.com/xjn-La-La-land/ucas-gpu-proj1) | 2026-01-14 21:46 | 2026-01-16 11:50 | 国科大《GPU架构与编程》大作业一：SCNN模型推理加速 |
| [ZiFengQiao/ucas_gpu_course_project_1](https://github.com/ZiFengQiao/ucas_gpu_course_project_1) | 2026-01-15 23:29 | 2026-01-15 23:32 | 国科大《GPU架构与编程》2025 秋大作业一：CUDA 手写 Conv/IF/Pool/FC 核函数实现脉冲卷积网络（SCNN）推理，含逐 kernel 性能分析与优化说明 |
| [ZiFengQiao/ucas_gpu_course_project_2](https://github.com/ZiFengQiao/ucas_gpu_course_project_2) | 2026-01-15 23:17 | 2026-01-15 23:25 | 《GPU架构与编程》大作业二：Unsloth LoRA微调Qwen 4B问答模型，含adapter测试合并与AWQ量化、Chroma向量库RAG，vLLM提供/predict推理服务，附吞吐延迟与RougeL压测脚本 |
| [RamenMaster1/GPU_homework](https://github.com/RamenMaster1/GPU_homework) | 2026-01-15 23:07 | 2026-01-15 23:10 | 这是国科大赵地老师的《GPU架构与编程》的大作业说明；homework1是大作业1，具体介绍见/homework1/readme.md |
| [Immersion-Dreaming/GPU_homework_2](https://github.com/Immersion-Dreaming/GPU_homework_2) | 2026-01-15 21:23 | 2026-01-15 21:24 | 2025年秋季国科大《GPU架构与编程》大作业二；本仓库实现了课程知识问答系统推理部署，目标是在评测环境中以本地权重、离线推理的方式回答《GPU架构与编程》课程相关问题。服务基于 FastAPI + vLLM，加载本地 Qwen2.5 微调权重，暴露 /predict API。 |
| [Immersion-Dreaming/GPU_homework_1](https://github.com/Immersion-Dreaming/GPU_homework_1) | 2026-01-15 21:15 | 2026-01-15 21:20 | 2025 秋季 国科大《GPU架构与编程》大作业一；> 基于 LeNet 结构的脉冲卷积神经网络（Spiking CNN, SCNN）推理，CUDA 实现 + PTX 优化。 |
| [xjn-La-La-land/ucas-gpu-proj2](https://github.com/xjn-La-La-land/ucas-gpu-proj2) | 2026-01-15 15:16 | 2026-01-15 15:52 | 国科大《GPU架构与编程》大作业二：GPU架构与编程专家模型微调与加速 |
| [YukinoStuki2/metax-llm-public](https://github.com/YukinoStuki2/metax-llm-public) | 2026-01-11 05:23 | 2026-01-13 23:55 | 微调Qwen大模型的推理部署与工具；2025年秋季中国科学院大学 国科大 《GPU架构与编程》课程项目二 |
| [fanyuheng-qianbai/gpu2](https://github.com/fanyuheng-qianbai/gpu2) | 2026-01-13 20:58 | 2026-01-13 21:11 | 2025年秋季国科大《GPU架构与编程》大作业二 |
| [fanyuheng-qianbai/GPU1](https://github.com/fanyuheng-qianbai/GPU1) | 2026-01-13 19:40 | 2026-01-13 19:50 | 2025年秋季国科大《GPU架构与编程》大作业一；这是一个基于原生 CUDA C++ 实现高性能脉冲神经网络（SNN）推理项目。该项目专为 FashionMNIST 数据集设计，通过手动优化的 CUDA Kernels 实现了全脉冲神经网络的前向传播，包含卷积层（Conv）和全连接层（FC）的脉冲动力学模拟。 |
| [huee-ops/UCAS-GPU-Homework-2-Vllm](https://github.com/huee-ops/UCAS-GPU-Homework-2-Vllm) | 2026-01-13 16:03 | 2026-01-13 16:07 | 2025年秋季国科大《GPU架构与编程》大作业二；项目名称 ：基于 vLLM 的 Qwen3-0.6B 大模型高性能推理服务 |
| [huee-ops/UCAS-Homework-1-SCNN](https://github.com/huee-ops/UCAS-Homework-1-SCNN) | 2026-01-13 15:45 | 2026-01-13 15:58 | 2025年秋季国科大《GPU架构与编程》大作业一：基于 CUDA 的 SNN 推理优化；> 注意 ：本 README 同时也作为本次大作业的说明文档。 |
| [Iammarcus1/GPU_homework1](https://github.com/Iammarcus1/GPU_homework1) | 2026-01-13 10:03 | 2026-01-13 10:19 | GPU homework1；CUDA Spiking CNN SCNN Inference Engine |
| [HeJW0303/GPU_homework1](https://github.com/HeJW0303/GPU_homework1) | 2026-01-12 01:52 | 2026-01-13 01:37 | GPU 架构与编程大作业 1（2025 秋季｜中国科学院大学）；本仓库为 2025 年秋季中国科学院大学《GPU架构与编程》课程 大作业 1 的开源提交版本。项目目标是在 GPU 上实现一个用于 FashionMNIST 的 脉冲卷积神经网络（SCNN, Spiking Convolutional Neural Network） 推理程序，并在评测要求的格式下输出 推理耗时与准确率 。 |
| [HeJW0303/GPU_homework2_paratera](https://github.com/HeJW0303/GPU_homework2_paratera) | 2026-01-12 02:28 | 2026-01-12 02:29 | GPU 推理服务（2025 秋季国科大《GPU架构与编程》大作业 2）；本仓库用于完成 2025 年秋季中国科学院大学《GPU架构与编程》课程的大作业 2：在评测机（judge）环境中提供一个可被 HTTP 调用的批量推理服务，并配套本地评测脚本。 |
| [SLDRMK/GPU_LLM_Inference_Paratera](https://github.com/SLDRMK/GPU_LLM_Inference_Paratera) | 2026-01-07 07:19 | 2026-01-11 20:54 | Paratera Demo UCAS-GPU-LLM-Inference；1. 项目简介 Introduction |
| [SLDRMK/GPU_SCNN_Inference](https://github.com/SLDRMK/GPU_SCNN_Inference) | 2026-01-11 20:38 | 2026-01-11 20:51 | 中国科学院大学 2025 秋《GPU 架构与编程》大作业一：SCNN 加速推理系统；1. 简介（Intro） |
| [justcyl/gpu-hw1](https://github.com/justcyl/gpu-hw1) | 2026-01-10 21:32 | 2026-01-10 21:50 | 2025年秋季国科大《GPU架构与编程》大作业一 |
| [justcyl/metax-qwen-oss](https://github.com/justcyl/metax-qwen-oss) | 2026-01-10 21:09 | 2026-01-10 21:15 | 2025年秋季国科大《GPU架构与编程》大作业二 |
| [Elivis-AI/ucas-gpu-proj2](https://github.com/Elivis-AI/ucas-gpu-proj2) | 2026-01-08 09:22 | 2026-01-10 21:02 | > 2025年秋季国科大《GPU架构与编程》大作业二项目代码：英伟达设备上的大模型推理服务；- Dockerfile : 用于构建容器镜像的配置文件。 |
| [Elivis-AI/ucas-gpu-proj1](https://github.com/Elivis-AI/ucas-gpu-proj1) | 2025-10-23 08:17 | 2026-01-10 20:15 | CUDA实现简单脉冲神经网络；> 2025年秋季国科大《GPU架构与编程》大作业一项目：使用CUDA实现脉冲网络在FashionMNIST上的推理程序。 |
| [qwertycxz/GPU-2025](https://github.com/qwertycxz/GPU-2025) | 2025-12-11 18:44 | 2026-01-08 18:02 | 2025年秋季国科大《GPU架构与编程》；大作业1：优化，使用了RAII优化代码风格，使用了shared memory和tiling等优化矩阵乘法性能。 |
| [tsyhahaha/CUDA-NN](https://github.com/tsyhahaha/CUDA-NN) | 2024-09-20 12:49 | 2025-12-29 17:42 | 2024 Annual Course Project of GPU for UCAS. It includes some basic learning code for CUDA, as well as the CUDA implementation of PointNet's inference and training. |
| [huee-ops/UCAS-GPU1](https://github.com/huee-ops/UCAS-GPU1) | 2025-11-02 19:16 | 2025-11-02 19:20 | " UCAS-GPU1"；" UCAS-GPU1" |
| [ZyEng-Art/PointNet_Reasoning_ByTrition](https://github.com/ZyEng-Art/PointNet_Reasoning_ByTrition) | 2024-11-10 21:07 | 2024-12-22 21:23 | 国科大GPU架构与编程附加题：以 Triton 内核实现 PointNet 网络推理，矩阵乘、转置等算子均手写 Triton 实现，附训练与测试脚本 |
| [xql5891129/GPU_Course](https://github.com/xql5891129/GPU_Course) | 2024-12-08 17:10 | 2024-12-09 22:47 | 这是中国科学院大学GPU架构与编程课程的作业，使用CUDA从0实现PointNet模型的推理训练 |
| [Soappyooo/pointnet_triton_train](https://github.com/Soappyooo/pointnet_triton_train) | 2024-11-30 11:52 | 2024-12-03 14:11 | UCAS国科大2024课程《GPU架构与编程》大作业2，编写pointnet的triton训练和推理程序。 |
| [Soappyooo/pointnet_cuda_eval](https://github.com/Soappyooo/pointnet_cuda_eval) | 2024-10-15 23:05 | 2024-12-01 09:59 | UCAS国科大2024课程《GPU架构与编程》大作业1，编写pointnet的cuda推理程序。 |
| [ZyEng-Art/PointNet_Reasoning_By_Cuda](https://github.com/ZyEng-Art/PointNet_Reasoning_By_Cuda) | 2024-10-09 20:27 | 2024-11-10 20:57 | 国科大「GPU架构与编程」课程作业：用CUDA实现PointNet点云网络推理，含矩阵乘/一维卷积共享内存优化与batch并行，附PyTorch训练代码与模型参数 |
| [jxm2001/ucas-gpu-cnn](https://github.com/jxm2001/ucas-gpu-cnn) | 2023-12-19 10:20 | 2024-01-02 16:06 | 国科大《GPU架构与编程》作业代码，仅供参考学习，请勿抄袭 |
| [jxm2001/ucas-gpgpu-sim](https://github.com/jxm2001/ucas-gpgpu-sim) | 2023-12-19 10:22 | 2024-01-02 16:04 | 国科大《GPU架构与编程》作业代码，仅供参考学习，请勿抄袭 |
