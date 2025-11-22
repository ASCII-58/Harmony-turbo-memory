---
title: OH_NN_QuantParam-结构体-C API-Neural Network Runtime Kit（Neural Network运行时服务）-AI
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-neuralnetworkruntime-oh-nn-quantparam
generated: '2025-10-18 19:06:31'
---

## 概述

支持设备PhonePC/2in1Tablet

量化信息。

在量化的场景中，32位浮点型数据根据以下公式量化为定点数据：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163105.38006804262967624577134877854658:50001231000000:2800:8003DF5D1AC2CD7B4FF9626283F5B90306599988673D67D86F362815005278B7.png)

其中s和z是量化参数，在OH_NN_QuanParam中通过scale和zeroPoint保存，r是浮点数，q是量化后的结果，q_min是量化后下界，q_max是量化后的上界，计算方式如下：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163105.06517174427668413298278712592884:50001231000000:2800:2A829DBF2C48091CAF43A81394D14742C045392184704AD229593E50D7E31737.png)

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163105.03169846390263896693759387194920:50001231000000:2800:BB8E7436BABC5B48DD8F1AB32FD15C1D494C7874B40845F55BD7B4A3EE82868F.png)

clamp函数定义如下：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163106.88470217070089547502977215854704:50001231000000:2800:FFB406A8FFA1B7201D5A917B237EF65F9774BF2FFC342369C059EEC73D46AB45.png)

**起始版本：** 9

**废弃版本：** 11

**替代接口：** [NN_QuantParam](capi-neuralnetworkruntime-nn-quantparam.md)

**相关模块：** [NeuralNetworkRuntime](capi-neuralnetworkruntime.md)

**所在头文件：** [neural_network_runtime_type.h](capi-neural-network-runtime-type-h.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| uint32_t quantCount | 指定numBits、scale和zeroPoint数组的长度。在per-layer量化的场景下，quantCount通常指定为1，即一个张量所有通道共享一套量化参数；在per-channel量化场景下，quantCount通常和张量通道数一致，每个通道使用自己的量化参数。 |
| const uint32_t \*numBits | 量化位数。 |
| const double \*scale | 指向量化公式中scale数据的指针。 |
| const int32_t \*zeroPoint | 指向量化公式中zero point数据的指针。 |
