# 小麦田间叶片病害目标检测数据集

> 链接: https://pan.baidu.com/s/17R-kxYCn03O-5OUtHkqRSQ?pwd=fupm 提取码: fupm

![效果图](https://i-blog.csdnimg.cn/direct/30b0e4d8a3634318ac6c4ea9e7c7d460.png)

## 数据集概述

本数据集围绕真实农业生产场景构建，聚焦于田间复杂环境下的小麦病害智能识别与精准定位任务，共 **2000张高分辨率图像**。

### 主要特征

- **数据规模**：2000张高分辨率图像
- **数据来源**：无人机巡检 + 实地采样
- **环境多样性**：多气候、多地貌、多生育期
- **任务类型**：目标检测（Object Detection）
- **适配模型**：YOLO 系列（YOLOv5 / YOLOv8 等）

### 类别信息

```
0 - BarleyYellowDwarf（大麦黄矮病）
1 - Healthy（健康叶片）
2 - LeafRust（叶锈病）
3 - PwderyMildew（白粉病）
```

### 标注格式

YOLO 标准格式：`<class_id> <x_center> <y_center> <width> <height>`

### 数据配置（data.yaml）

```yaml
path: wheat_dataset
train: train/images
val: valid/images

names:
  0: BarleyYellowDwarf
  1: Healthy
  2: LeafRust
  3: PwderyMildew
```

### 训练示例

```bash
yolo detect train \
  model=yolov8s.pt \
  data=data.yaml \
  epochs=150 \
  imgsz=640 \
  batch=16
```

### 适用场景

1. **农业监管与病害防控**：区域级小麦病害普查、热区分析
2. **无人机智能巡检系统**：实时病害目标检测、施药区域规划
3. **精准农业与数字农业平台**：病害程度量化评估、长期监测
4. **AI教学与科研实验**：小目标检测、复杂环境下模型鲁棒性评估
