# 海思项目任务2汇报材料说明

这个文件夹整理的是本次任务2的全部汇报材料，核心包括：

1. YOLO 模型训练结果
2. `.pt -> ONNX -> OM` 模型转换产物
3. A/B/C 数据增强实验结果
4. 检测样例图、训练曲线、混淆矩阵
5. PPT 汇报文件和原始任务文档

## 00_PPT汇报

用于正式汇报。

重点文件：

- `海思项目任务2_YOLO模型训练与转换汇报.pptx`
- `PPT预览图/`

汇报时优先打开 `.pptx`。

## 01_模型文件_pt_onnx_om

这是模型训练和海思转换链路的关键产物。

重点文件：

- `yolov5s_voc2012_20cls_3epochs.pt`
  - YOLOv5 训练后得到的 PyTorch 权重文件。
- `yolov5s_voc2012_20cls_3epochs_atc_clean2.onnx`
  - 从 `.pt` 导出的 ONNX 中间模型。
- `yolov5s_voc2012_20cls_3epochs_img320_int8_bin.om`
  - 使用 ATC 转换后得到的 Hi3519DV500 可部署模型。
- `atc_voc2012_img320_int8_bin_h3519.log`
  - ATC 转换日志。

这部分对应任务要求：

> 将 yolo 模型转化为适用海思的 .om 文件。

## 02_A真实baseline

真实 baseline 实验。

训练数据：

- CPPE-5 真实手套训练图

验证数据：

- CPPE-5 真实验证集

关键结果：

| 指标 | 数值 |
|---|---:|
| P | 0.769 |
| R | 0.607 |
| mAP50 | 0.666 |
| mAP50-95 | 0.340 |

重点文件：

- `cppe5_glove_yolov5s_baseline_best.pt`
- `A_results.png`
- `A_confusion_matrix.png`
- `cppe5_real_glove_baseline_report.md`

## 03_B普通增强实验

普通数据增强实验。

训练数据：

- CPPE-5 真实训练集
- 加强普通增强：颜色、缩放、平移、旋转、mosaic、mixup 等

验证数据：

- 仍然使用 CPPE-5 真实验证集

关键结果：

| 指标 | 数值 |
|---|---:|
| P | 0.777 |
| R | 0.689 |
| mAP50 | 0.696 |
| mAP50-95 | 0.283 |

结论：

普通增强提高了召回率和 mAP50，但降低了 mAP50-95，说明模型更容易检出目标，但框的精细定位变差。

## 04_C合成增强实验

合成数据增强实验。

训练数据：

- CPPE-5 真实训练集
- 额外加入 300 张合成手套样本

验证数据：

- 仍然使用 CPPE-5 真实验证集

关键结果：

| 指标 | 数值 |
|---|---:|
| P | 0.890 |
| R | 0.665 |
| mAP50 | 0.764 |
| mAP50-95 | 0.414 |

结论：

C 组综合效果最好，说明在小样本手套检测任务中，额外合成样本可以提升模型对真实验证集的检测效果。

注意：

当前 C 组使用的是 synthetic composite 数据，也就是从真实标注中裁出手套，再贴到生成背景上。它不是严格意义上的扩散模型生成图。

## 05_检测样例与预览图

这里放的是汇报时可以展示的图片。

重点文件夹：

- `A_detect_samples/`
- `B_detect_samples/`
- `C_detect_samples/`
- `C_synthetic_preview/`

重点图片：

- `abc_metrics_chart.png`
  - A/B/C 指标对比图。
- `pipeline.png`
  - `.pt -> ONNX -> ATC -> OM` 流程图。
- `sample_grid.png`
  - 检测样例与合成样本拼图。

## 06_报告与脚本

这里放的是可复盘材料。

包括：

- 数据集转换脚本
- 合成样本生成脚本
- PPT 生成脚本
- baseline 报告
- A/B 对比报告
- A/B/C 最终实验报告
- `notion_个人理解原文.md`
  - 来自 Notion 页面原文，只做 Markdown 排版，不做内容改写。

这些文件可以证明实验不是只做了 PPT，而是有真实脚本和真实产物。

## 07_原始任务文档

这里放的是老师/学长给的原始任务文档：

- `海思项目任务2(1) (1).docx`

## 汇报时建议打开顺序

1. 先打开 `00_PPT汇报/海思项目任务2_YOLO模型训练与转换汇报.pptx`
2. 讲到模型转换时，打开 `01_模型文件_pt_onnx_om`
3. 讲到实验结果时，打开 `05_检测样例与预览图/abc_metrics_chart.png`
4. 讲到检测效果时，打开 `05_检测样例与预览图/C_detect_samples`
5. 如果被问实验细节，打开 `04_C合成增强实验/cppe5_glove_abc_experiment_report.md`
