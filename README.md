# build-live2d

[English](README.en.md) · [制作流程](SKILL.md) · [MIT](LICENSE)

一个给 AI Agent 使用的 Live2D 制作与验收技能。从正面、侧面和背面设定图开始，指导 Agent 拆分原画、建立 Cubism 绑定，并在导出后检查 VTube Studio 模型。

如果角色抬手时肩膀突然变宽，先找出变化最大的那一帧。把旧版、同姿势参考和新版并排放在一起，就能检查是肩缝被手肘拖动，还是袖子的外轮廓发生了变化。仓库附带的离线工具可以定位这些帧。

## Lynn 模型回放与参考

从左到右依次是 **v14 模型回放、三维姿势参考、v15 模型回放**。三列使用相同的手臂轨迹。看第二行比心动作的第 24 帧，旧版的深褶沿前臂排开，新版把短褶集中在肘窝，袖口只留一道较长的斜折。

![Lynn 挥手、比心和敬礼时，v14、三维参考与 v15 的袖子同帧对比](docs/images/sleeve-comparison.jpg)

<details>
<summary>展开查看 v15 的 13 个手势与手部特写</summary>

顶部是第 13 个动作和手部局部放大图。下方展示其余 12 个动作，便于比较单手、双手和触脸时的手型与袖口遮挡。

![Lynn 的 13 个手势，包括挥手、点赞、嘘声、比心和敬礼](docs/images/gestures.png)

</details>

<details>
<summary>展开查看头部转向九宫格</summary>

这是头部绑定阶段的预览。以中央正脸为基准，横向看左右转头，纵向看抬头和低头。四角可以同时检查镜框与鼻梁的贴合、远侧眼睛的宽度和下颌轮廓。

![Lynn 在水平和俯仰参数分别为负 30 度、零度和正 30 度时的九种组合](docs/images/head-angles.jpg)

</details>

## 如何使用

把仓库克隆到项目中，让 Agent 读取 [SKILL.md](SKILL.md)。支持目录式技能的客户端也可以将整个仓库放在其技能目录下，保留文件夹名 `build-live2d`。

```sh
git clone https://github.com/stvlynn/build-live2d.git
cd build-live2d
python3 scripts/audit.py widths examples/widths.csv seam cap
```

示例使用合成数据。第 3 帧的肩缝间距比垂手时增加 3%，袖山外缘间距增加 1.25%。Windows 可将 `python3` 换成 `py -3`。

向 Agent 提供你有权使用的素材，并说明目标交付物。可以从这条指令开始。

> 读取 build-live2d/SKILL.md，根据附件三视图制作半身模型。先生成斜转头、闭眼和抬手的同机位参考，检查后再绑定。导出后回放，给出最差帧和修正前后的对照。分别说明生图、程序渲染和实际查看的帧数。

## 制作流程

| 阶段 | 需要检查的内容 |
| --- | --- |
| [参考图与拆件](references/art.md) | 对齐三视图比例，确认左右与遮挡，生成同机位参考，补绘运动中会露出的区域 |
| [绑定与返修](references/rig.md) | 检查转头时的下颌、眼睑接触、口型、发束惯性、肩肘腕和手势 |
| [布料与光影](references/cloth.md) | 结合五篇研究，分别检查轮廓、局部压褶、阴影和动作连续性 |
| [回放与交付](references/release.md) | 重开源工程，回放导出模型，核对面捕、快捷键和安装包 |

## 离线检查

工具只依赖 Python 3 标准库。下列路径是占位示例，请替换成实际文件。

```sh
python3 scripts/audit.py model Avatar/Avatar.model3.json --vts Avatar/Avatar.vtube.json
python3 scripts/audit.py widths examples/widths.csv seam cap --limit 4
python3 scripts/audit.py frames before reference after --count 78 --out compare.html
```

- **model** 检查文件引用、大小写、动作资源和键盘组合。发现空键位时会列出提示。没有 VTube Studio 配置时可省略 `--vts` 和对应路径。
- **widths** 读取自行测量的 CSV。每个动作从第 1 帧开始连续编号，默认用首帧作基准。用 `--base 200 240` 指定两个基准宽度。任一绝对偏差超过 `--limit` 指定的百分比时返回非零退出码。
- **frames** 每次比较一个动作。三个目录放入同尺寸、同机位的 PNG，按 `001.png` 到 `078.png` 命名。打开生成的 HTML，用左右键切帧。页面引用原图，分享时需保留相对路径，输出文件应使用新文件名。

脚本不会自动从图片提取关节，也不会渲染模型。生成参考图需要接入生图工具，原生工程制作和回放需要相应的 Cubism 工具及兼容运行时。离线检查通过后仍须目视检查和客户端实测。

## 许可

本仓库的原创脚本和文档采用 [MIT 许可证](LICENSE)。Lynn 的角色设计和示例图片仅作效果展示，不在 MIT 授权范围内。仓库未包含模型源文件、Cubism SDK 或 VTube Studio。第三方软件和引用论文遵循各自的许可条件。本项目独立维护。
