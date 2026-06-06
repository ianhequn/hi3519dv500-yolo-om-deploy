# Hi3519DV500 YOLO 训练与 OM 转换

这个仓库按 Notion 页面 `基于hi3519dv500的嵌入式开发` 整理。

重点不是只训练 YOLO，而是记录：

```text
YOLOv5 训练
-> best.pt
-> ONNX
-> ATC + 量化校准
-> .om
-> Hi3519DV500 NPU 部署准备
```

## Notion 页面结构

```text
基于hi3519dv500的嵌入式开发
-> yolo训练
   -> yolo的版本的更迭
   -> .pt是什么
   -> 实践过程（测试版）
   -> 实例训练（voc版）
-> 为什么要使用文件转换
-> 转换实例
-> 该任务的个人理解
-> 生成式网络对yolo的数据加强的作用
```

学习总结见：

```text
docs/notion-learning-summary.md
```

## 仓库内容

```text
artifacts/       .pt / .onnx / .om / ATC log
report-assets/   PR/F1/confusion matrix 等验证图
docs/            Notion 理解、任务材料和代码说明
```

## 当前阶段

已完成：

- YOLOv5s + VOC2012 训练记录
- `.pt -> .onnx -> .om` 转换链路
- ATC 参数问题处理
- ONNX 兼容性清理
- 量化校准输入准备

下一步：

- 板端加载 `.om`
- 喂输入
- 读取输出
- 接 YOLO 后处理
- 对接云台/摄像头跟踪链路

