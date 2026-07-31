# 20260731 会议纪要

> 20260731

主持人

- Tencent：仇实

与会人

- Tencent：胡意凡
- NICE Lab：张一鸣、张峰玮
- 沐曦：聂成蛟、张炳选、叶利境
- 沐风

下次会议预计安排线下 meeting

# Agenda

Tutti 项目简介与设计思想

Roadmap 讨论

明确合作分工

# Tutti 项目简介与设计思想

## Tutti 设计理念

- GPU launch IO 的 GPU 存储系统运行时
- 通过 GeminiFS 的思想与现有存储系统兼容

## 代码重构

稳定公共 noun，隔离私有 verb

namespace 和 transport 正交分离

NVIDIA-first CUDA-like API

能力不支持必须显式失败

## 硬件抽象划分

snvme 内核模块

- 支持不同的 linux kernel
- GPU pim/map 通过 `peer_memory_ops` 隔离

上层运行时库

- 参考 mooncake 加速器硬件隔离方案

IO Kernel

- 宏、PTX 需要厂商支持

## **Tutti runtime 与后端存储的解耦**

DataPath SPI

- DMA register 位于 DataPath 层

StorageTargetResolver + DataPath + Binding：两个正交的扩展轴

- Resolver 回答"目标在哪、物理地址是什么"，DataPath 回答"怎么把字节搬过去"

怎么增加新的 IO 路径

多 NVMe 设备组合（striping）

- Datapath 中进行实现

## 上层应用的集成方式

使用 `StorageRuntime` 的接口

# Roadmap 讨论

## 硬件适配

内核版本扩展

- 选择少量使用较广的 kernel 版本进行适配

多厂商加速卡

- 需要沐曦 review，硬件测试
  - 希望可以在 8 月 14/15 号 release

## Benchmark & 性能 Metrics

添加 Tutti benchmark 体系

现有问题

- 在性能较弱的 GPU 上，batch kernel GPU 占用高，可能与 L1 cache 较小相关
- IO Kernel 存在长尾现象

沐曦

- 压缩线程资源，每个线程提交多次，稳定 GPU 计算资源

## 生态集成

Tutti 对写可能需要双路径的支持

- vllm/lmcache/mooncake

## 性能优化

## Scale out/scale up 扩展

# 协作分工讨论

## Maintainer

沐曦：先做好重构后的适配，再考虑添加 maintainer

## 测试

# 问题讨论

Q1（仇实）：使用 cu 写的函数，可以直接变成沐曦硬件可以运行的 GPU kernel 吗？

A（沐曦）：可以，但是需要用沐曦的编译器

Q2（仇实）：IO Kernel 是否在沐曦硬件上需要替换

A（沐曦）：需要替换

Q3（沐曦）：厂商需要添加编译宏？

A（仇实）：宏、PTX、memory ordering、需要厂商支持。

Q4（沐曦）：厂商添加的源码是在子文件夹吗？

A（仇实）：Datapath 中每一个厂商添加一两个文件进行宏替换

Q5（仇实）：生态集成在 vllm 中有没有什么建议

A（沐曦）：现在是作为与 LMCache 并列的 connector 吗？

Q（沐曦）：计划中选择什么路径？

A（仇实）：作为独立的 kv connector，直接对接 vllm

Q6（沐曦）：对 nvmeof 有什么规划吗

A（仇实）：后半年可以增加 datapath 增加 nvmeof