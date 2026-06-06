# Notion 学习总结：基于hi3519dv500的嵌入式开发

> 本文按 Notion 父页面结构整理，只写已读取页面中的理解和实验记录。

## 父页面结构

```text
基于hi3519dv500的嵌入式开发
-> 文件整理
-> vdec sample流程
-> pelco-d云台协议
-> vs code阅读
-> 第一次的命令终端是什么
-> yolo训练
-> 为什么要使用文件转换
-> 转换实例
-> 该任务的个人理解
-> 生成式网络对yolo的数据加强的作用
```

本仓库主要整理 `yolo训练`、模型转换、个人理解和生成式数据增强这几支。

## yolo训练

Notion 中任务链路是：

```text
数据集
-> 训练 YOLO
-> 得到 .pt
-> 导出 .onnx
-> 转成 .om
-> 放到海思/昇腾推理环境里跑
```

### YOLO 版本理解

Notion 中记录：

```text
YOLOv1：理解 YOLO 思想
YOLOv5/YOLOv8：工程可用、可训练、可部署
```

YOLOv1 适合理解 grid、bbox、confidence、class probability、loss、NMS。YOLOv5 是工程化目标检测器，有 Backbone、Neck、Head、多尺度检测和成熟导出链路。当前任务优先 YOLOv5，因为 `.pt -> onnx -> om` 的资料更多，更适合先跑通部署闭环。

### .pt 是什么

Notion 中记录：

```text
.pt = 训练好的 YOLO 模型参数
best.pt = 验证集效果最好的模型
last.pt = 最后一轮训练结束时的模型
```

`.pt` 主要给 PyTorch 使用，不一定能直接在海思板子上运行。

## 训练实验

### coco128 测试版

```text
模型：YOLOv5s
数据集：coco128
epochs：10
设备：CPU
```

指标：

```text
1 epoch:
P = 0.460
R = 0.493
mAP50 = 0.454
mAP50-95 = 0.266

10 epochs:
P = 0.686
R = 0.523
mAP50 = 0.593
mAP50-95 = 0.344
```

Notion 中的判断：模型确实在学习，但 coco128 是通用小数据集，不是最终场景数据。bus 图出现误检，说明训练轮数不是唯一核心，数据质量、类别、标注、验证集更关键。

### VOC2012 实例训练

```text
数据集：Pascal VOC 2012
类别数：20 类
训练图：5717 张
验证图：5823 张
模型：YOLOv5s
输入尺寸：320
epochs：3
设备：CPU
```

三轮指标：

```text
epoch 0:
P = 0.471
R = 0.414
mAP50 = 0.407
mAP50-95 = 0.209

epoch 1:
P = 0.631
R = 0.585
mAP50 = 0.609
mAP50-95 = 0.306

epoch 2:
P = 0.704
R = 0.630
mAP50 = 0.679
mAP50-95 = 0.395
```

Notion 中的判断：继续训练确实有效，模型明显变好。`person` 类表现不错，适合后续“摄像头检测人 -> 算框中心 -> 控制云台跟踪”。

## 为什么要使用文件转换

Notion 中的文件角色：

```text
.pt：PyTorch 训练权重
.onnx：通用模型交换格式
.om：海思/昇腾推理用的离线模型格式
```

可以理解成：

```text
.pt 是训练产物
.onnx 是中间通用格式
.om 是部署产物
```

## 转换实例

Notion 中记录的转换链路：

```text
.pt -> .onnx -> ATC -> .om
```

关键产物：

```text
yolov5s_voc2012_20cls_3epochs.pt
yolov5s_voc2012_20cls_3epochs_atc_clean2.onnx
yolov5s_voc2012_20cls_3epochs_img320_int8_bin.om
```

遇到的问题：

```text
1. ATC 参数版本不一致，--log 不被识别，改用 --log_level=1。
2. 新版 PyTorch 导出的 ONNX 含 ATC 不认识的 Resize/Upsample 属性。
3. ATC 需要量化校准数据 image_list。
```

## 该任务的个人理解

Notion 中整理的核心理解：

```text
YOLOv5 训练 -> best.pt -> ONNX -> ATC + 量化校准 -> .om -> 板端 NPU 加载推理
```

`best.pt` 适合 PyTorch 环境；ONNX 是中间格式；ATC 是海思/昇腾平台模型编译器；量化校准用于把高精度计算映射到更适合边缘端 NPU 的低精度计算。

## 生成式网络对 YOLO 数据增强的作用

Notion 中实验设计：

```text
A 组：只用真实数据训练 YOLOv5
B 组：真实数据 + 普通增强训练 YOLOv5
C 组：真实数据 + 生成式图片训练 YOLOv5
```

对比指标：

```text
Precision
Recall
mAP50
mAP50-95
误检情况
漏检情况
```

流程：

```text
找真实手套检测数据集
-> 转成 YOLO 格式
-> 训练 YOLOv5 baseline
-> 生成一批手套图片
-> 给生成图片标注
-> 混入训练集重新训练
-> 对比指标
-> 写实验分析
```

