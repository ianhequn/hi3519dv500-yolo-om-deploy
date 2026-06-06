# YOLOv5 代码部分说明

本文件夹放的是本次任务用到的 YOLOv5 源码。

路径：

```text
08_YOLO代码部分/yolov5
```

## 1. 核心入口文件

| 文件 | 作用 |
|---|---|
| `train.py` | 训练 YOLOv5 模型，输入数据集配置 `.yaml`，输出 `.pt` 权重 |
| `detect.py` | 使用训练好的 `.pt` 权重做图片/视频检测 |
| `val.py` | 在验证集上评估模型，输出 P、R、mAP 等指标 |
| `export.py` | 将 `.pt` 导出为 ONNX 等格式 |

## 2. 核心目录

| 目录 | 作用 |
|---|---|
| `models/` | YOLOv5 网络结构定义，包括 backbone、neck、detect head |
| `utils/` | 数据加载、loss、NMS、指标计算、绘图等工具函数 |
| `data/` | 数据集配置、超参数配置 |
| `classify/` | YOLOv5 分类任务相关代码，本任务主要不用 |
| `segment/` | YOLOv5 分割任务相关代码，本任务主要不用 |

## 3. 本次训练用到的典型命令

训练真实 baseline：

```bash
cd /home/ian/yolo_task2/yolov5
source ../.venv/bin/activate

python train.py \
  --img 320 \
  --batch 8 \
  --epochs 10 \
  --weights yolov5s.pt \
  --data /home/ian/generative_glove_yolo/datasets/cppe5_glove_yolo.yaml \
  --hyp data/hyps/hyp.scratch-low.yaml \
  --project /home/ian/generative_glove_yolo/runs/train \
  --name cppe5_glove_real_baseline_10e_clean \
  --workers 0 \
  --exist-ok
```

检测验证集：

```bash
python detect.py \
  --weights /home/ian/generative_glove_yolo/runs/train/cppe5_glove_real_plus_synthetic_10e/weights/best.pt \
  --source /home/ian/generative_glove_yolo/datasets/cppe5_glove_yolo/images/val \
  --imgsz 320 \
  --conf-thres 0.25
```

导出 ONNX：

```bash
python export.py \
  --weights best.pt \
  --img 320 \
  --batch 1 \
  --include onnx
```

## 4. `.pt`、ONNX、OM 的关系

```text
train.py 训练
    ↓
best.pt
    ↓ export.py
ONNX
    ↓ ATC
OM
    ↓
Hi3519DV500 推理部署
```

其中：

- `.pt`：PyTorch 训练权重，适合在电脑上继续训练/检测。
- `.onnx`：中间交换格式，用于模型转换。
- `.om`：ATC 转换后的海思/昇腾部署模型。

## 5. 汇报时怎么讲

可以这样说：

> 本次任务不是自己从零实现 YOLO，而是基于开源 YOLOv5 工程完成训练、验证、推理和模型导出。核心代码入口是 train.py、detect.py 和 export.py。训练得到的 .pt 权重不能直接部署到 Hi3519DV500，所以需要先导出 ONNX，再通过 ATC 转换成 .om。

