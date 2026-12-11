---
name: automotive-vizcom-workbench
description: 用于整理 Vizcom 画板、复用底图资产、设置可比较的分支及预留右侧生成区域。
---

# Vizcom 图版推敲

视频镜头使用独立维护的 [Animate 流程](https://github.com/wilsonreal747/vizcom-mcp/blob/main/docs/ANIMATE.md)：本地视频上传与图片导入 → 素材连接 → 画幅、Fast/Pro、音频及秒数设置 → 单次生成 → 查询原输出 ID → MP4 下载。先发现实际工具；节点修改不等于生成，输出可播放不等于设计认可。影片表达转交 automotive-video-director；参数、格式限制和任务恢复只在工具仓库维护。

本包负责汽车设计试验的分区、比较和验收。需要读写实际画板时调用独立维护的 [vizcom-workbench 技能](https://github.com/wilsonreal747/vizcom-mcp/blob/85143038349ae2f7a7560d0c7fdcba29e8cc72ef/skills/vizcom-workbench/SKILL.md)，传入画板、可复用的同板 Drawing、输入顺序、目标操作和预计批量。先核对宿主已发现的操作和认证状态，回读节点或输出编号，再将通过检查的图转入交付。

链接快照的 MCP 包声明为 0.1.0。下方留位脚本采用 0.2.0 的显式首图坐标和横向间距约定。使用其它版本或客户端自动落位时，先用对应实现或已有结果核对坐标与间距；未校准时只能给出预计占地。[上游版本声明](https://github.com/wilsonreal747/vizcom-mcp/blob/85143038349ae2f7a7560d0c7fdcba29e8cc72ef/package.json)

先读实时画板并核对输入顺序、结果关联、坐标和版本。按[工作区与布局](references/board.md)划分整车、局部和变量矩阵。将历史结果移出操作卡右侧的预计结果区。

MCP 0.2.0 的显式布局可运行随包的[留位工具](scripts/plan-right-lane.mjs)：用 Node.js 执行 `node scripts/plan-right-lane.mjs board.json plan.json`。计划包含 nodeId、sectionId、count、width、height、reserveHeight，单位为画板显示尺寸。工具只计算；退出码 2 表示空间冲突。客户端自动布局按实测校准。修改图版后回读图片、提示词、有序引用和位置。连接或调用能力以当前工具为准。[Vizcom MCP](https://github.com/wilsonreal747/vizcom-mcp)
