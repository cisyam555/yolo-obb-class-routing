# YOLO OBB 按类路由与音圈缺陷检测

面向工业音圈缺陷检测的视觉方法与可运行参考项目：以 YOLO OBB 为检测前端，
对齐三路候选预测，再按类别路由，并对右焊盘杂铜进行带一致性条件的加权。

English: NumPy class routing and conditional blending for aligned OBB predictions,
with an industrial defect detection workflow, examples, tests and ONNX verification.

## 项目内容

| 文件 | 内容 |
| --- | --- |
| [方法文章](docs/method.md) | 数据检查、训练基线、候选路由、条件融合、部署和消融设计 |
| [核心实现](src/yolo_obb_routing/routing.py) | 仅依赖 NumPy 的 OBB 候选路由 |
| [合成示例](examples/demo.py) | 无需模型和数据即可运行 |
| [ONNX 对照工具](examples/verify_onnx_routing.py) | 用调用者提供的 ONNX 验证路由子图 |
| [单元测试](tests/test_routing.py) | 路由、加权、并列、batch、空候选和非法参数 |
| [验证报告](reports/onnx-routing.json) | 5 组合成输入的数值对照与环境信息 |
| [数据配置示例](configs/data.example.yaml) | 六类目标的训练数据配置模板 |

## 模型与数据

- [下载模型与接口说明](docs/models.md)：三分支路由 ONNX、单模型 PT/ONNX、SHA-256 校验文件。
- [模型 Releases](https://github.com/cisyam555/yolo-obb-class-routing/releases/tag/models-v0.1.0)。
- [数据集官方入口与整理方法](docs/dataset.md)：训练图片 600 张、调参图片 100 张；按主办方要求获取和使用，仓库不重新分发原图与标注。

## 快速运行

Python 3.10+，核心依赖只有 NumPy。

```bash
git clone https://github.com/cisyam555/yolo-obb-class-routing.git
cd yolo-obb-class-routing
python -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[test]"
python examples/demo.py
python -m pytest -q
```

示例应输出 `Synthetic routing OK: (1, 11, 8)`，单元测试应为 `32 passed`。

```python
from yolo_obb_routing import route_obb_predictions

# p0、p1、p2：候选顺序一致的浮点数组，shape 为 (B, 11, N)
# 通道：cx, cy, w, h, 六类概率, angle
output = route_obb_predictions(
    [p0, p1, p2],
    class_routes=(None, 0, 1, None, 2, None),
    blend_class=3,
    blend_weights=(0.6, 0.3, 0.1),
)
```

输入为解码后的候选，不是图像或模型路径。输出需继续做置信度过滤、旋转 NMS 与坐标还原。

## 六类路由

先在每个候选位置比较各分支的最高类别概率，得到初选 S，再根据 S 的类别取出完整候选。

| 初选类别 | 输出来源 |
| --- | --- |
| 正常音圈 | S |
| 音圈偏移 | 分支 0 |
| 左焊盘杂铜 | 分支 1 |
| 右焊盘杂铜 | S 与加权结果都判为该类时使用 0.6/0.3/0.1 加权，否则取 S |
| 音圈杂铜 | 分支 2 |
| 音圈缺失 | S |

路由标签固定于初选阶段，切换后不递归路由。加权覆盖完整候选向量，包括几何和角度。

## 训练与 ONNX 导出示例

训练使用可选的 Ultralytics 工具，与 NumPy 路由库分开安装。准备自己的 OBB 数据后，
将数据配置模板复制为 `data.yaml` 并填写数据根目录。

```bash
python -m pip install -e ".[train]"
cp configs/data.example.yaml data.yaml
yolo obb train model=yolo11s-obb.pt data=data.yaml imgsz=640 rect=False epochs=100 batch=8 seed=0 fliplr=0 flipud=0 project=runs/obb name=baseline
yolo export model=runs/obb/baseline/weights/best.pt format=onnx imgsz=640 batch=1 dynamic=False half=False opset=17 nms=False
```

以上为训练起点，参数根据数据和显存调整。左右语义未核实时先关闭翻转增强。
单模型导出命令不负责合成三分支 ONNX；路由库可以在三路解码后的预测上直接调用。
数据集通过[官方入口](docs/dataset.md)获取，项目模型可在 [Releases](https://github.com/cisyam555/yolo-obb-class-routing/releases/tag/models-v0.1.0) 下载。

## ONNX 路由一致性验证

```bash
python -m pip install -e ".[verify]"
python examples/verify_onnx_routing.py your_model.onnx --report report.json
```

工具针对本文三分支图的名称与布局，可接受含 `model.onnx` 的 ZIP。
可选加上 `--single-model your_single_model.onnx` 比较初始化张量。
[报告](reports/onnx-routing.json)中 5 组合成输入的最大绝对误差均为 0；
它验证路由计算一致性，不代表真实图像的准确率或融合收益。

## 适用条件

- 三路候选的索引、类别顺序、坐标尺度、图像预处理和角度约定必须一致。
- 相同候选索引不保证预测同一物体；该策略不等同于检测框匹配或 WBF。
- 角度采用线性平均，跨周期边界时可能不适用。
- 三个检测网络仍需执行，部署时应比较实际精度、时延与内存。

## 相关贡献与许可

视觉模块贡献：[RobotForge PR #9](https://github.com/CGmoke/robot-forge/pull/9)。

参考实现采用 [Apache-2.0](LICENSE)，外部工具与模型按各自许可使用，见 [NOTICE](NOTICE)。
