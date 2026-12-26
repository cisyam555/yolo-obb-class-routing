# 数据集官方获取入口

比赛数据说明列出的官方入口如下。请通过 Codabench 按比赛要求获取数据，
并遵守主办方规定的使用范围。

| 数据部分 | 图片数 | 官方入口 |
| --- | --- | --- |
| 训练图片 | 600 张 | [Codabench 数据集 1163930](https://www.codabench.org/datasets/1163930/) |
| 调参图片 | 100 张 | [Codabench 数据集 1163928](https://www.codabench.org/datasets/1163928/) |

官方包名分别为 `obb_train_images_600.zip` 与 `obb_tuning_images_100.zip`，
内部图片目录为 `train_images/` 与 `tuning_images/`。官方训练/调参图片不附标签，需自行标注。

## 使用范围

比赛数据说明规定：公开数据仅限本次竞赛和经许可的相关教学活动使用；
未经许可不得转售、公开发布、上传其他数据平台或向非本队成员提供。
因此本仓库提供官方入口和数据配置模板，不重新分发原图与标注。

## 整理为 YOLO OBB 数据

训练与调参目录中可能存在同名但内容不同的图片，须保留独立目录：

```text
data/coil/
├── images/
│   ├── train/
│   └── val/
└── labels/
    ├── train/
    └── val/
```

复制 [数据配置模板](../configs/data.example.yaml) 为自己的 `data.yaml`，修改 `path`。
保持图片与对应标签的文件名匹配；OBB 标签每行采用
`class_id x1 y1 x2 y2 x3 y3 x4 y4`，四点按轮廓顺序排列，坐标归一化。

类别顺序见[方法文章](method.md)。正常图像只标一个覆盖完整产品的 normal 框；
存在缺陷的图像不同时标 normal 框，一张图像可以包含多个缺陷目标。
