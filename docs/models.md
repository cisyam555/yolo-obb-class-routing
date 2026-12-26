# 模型下载与接口说明

模型发布在 [Releases：models-v0.1.0](https://github.com/cisyam555/yolo-obb-class-routing/releases/tag/models-v0.1.0)。

| 文件 | 内容 | 压缩包大小 |
| --- | --- | --- |
| [coil-obb-routed-onnx.zip](https://github.com/cisyam555/yolo-obb-class-routing/releases/download/models-v0.1.0/coil-obb-routed-onnx.zip) | 根目录 `model.onnx`，包含三分支与按类路由 | 约 95.73 MiB |
| [coil-obb-baseline-pt-onnx.zip](https://github.com/cisyam555/yolo-obb-class-routing/releases/download/models-v0.1.0/coil-obb-baseline-pt-onnx.zip) | `best.pt`、`model.onnx` 和原模型说明 | 约 49.19 MiB |
| [SHA256SUMS.txt](https://github.com/cisyam555/yolo-obb-class-routing/releases/download/models-v0.1.0/SHA256SUMS.txt) | 两个压缩包的 SHA-256 校验值 | 文本 |

精确大小、压缩包和各成员文件的 SHA-256 见 [模型清单](../reports/model-artifacts.json)。

## ONNX 输入与输出

两份 ONNX 均为固定输入 `images: float32[1,3,640,640]`，
输出 `output0: float32[1,11,8400]`，opset 17。
输入采用 RGB、归一化 NCHW，并与模型匹配地处理 letterbox。
输出为 `cx,cy,w,h`、六类概率和角度，需要继续进行置信度过滤、旋转 NMS 与坐标还原。

类别顺序为：`Normal_Coil`、`Coil_displacement`、`Left_Pad_Stray_Copper`、
`Right_Pad_Stray_Copper`、`Coil_Stray_Copper`、`Coil_missing`。
路由 ONNX 已包含三路检测与融合，不需要在其输出上再次执行 NumPy 三分支路由。

## 校验与验证

将两个 ZIP 和校验文件下载到同一目录：

```bash
sha256sum -c SHA256SUMS.txt
```

解压路由模型后，可以在项目安装了验证依赖的环境运行：

```bash
python -m pip install -e ".[verify]"
python examples/verify_onnx_routing.py model.onnx --report report.json
```

完整检测需要有权使用的图片以及对应预处理、解码和旋转 NMS。路由验证工具仅检查路由子图。

## 来源与许可

发布文件为项目使用的音圈 OBB 模型包，模型文件内容保持不变。
模型元数据声明 `AGPL-3.0`，请遵守 Ultralytics 对应许可或适用的商业授权；
本仓库 Apache-2.0 的代码许可不替代模型许可。模型下载包不包含原始数据集或标注。

压缩包附带的模型说明仅对应其中的单模型；数值验证范围见[方法文章](method.md)。
本发布不提供线上比赛成绩或模型精度收益的重新评测结论。
