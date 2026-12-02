# 按产物调度技能

| 任务 | 选用能力 |
| --- | --- |
| 项目表达、现行车型基准 | automotive-exterior-chief-designer |
| 对标、拉片、来源记录 | automotive-reference-library；需提取原片时按任务用 learn-video-knowledge / douyin-video-learning |
| 实拍剪辑、音画分轨 | 现有剪辑工程；wilson-video-director / video-use；音源按需用 media-use |
| 镜头规划、程序化动效 | video-shotcraft；现有 HyperFrames 或 Remotion 工程沿用同一体系 |
| 风格提炼、新图示意 | style-sampling / reverse-any-video；车型图按需用 automotive-image-edit |

交接只带任务、素材、改项、锁定项、时间段、输出规格与验收条件。加载实际需要的能力，沿现有工程和许可；商业项目先核第三方素材与组件的使用范围。

## Vizcom 补镜

1. 按 [迭代 SOP](revision-workflow.md) 选短视频和设计/材质图；把素材 ID 接入 Animate。提示词写本轮的一件事。参数记录画幅、时长、Fast/Pro 与音频开关。
2. 按同提示、同素材、同参数投 2–3 条。保存每条 outputId；只读同一任务到成功/失败，再下载 MP4。已确认提交的任务遇等待就查状态。
3. 工具调用、上传规格和参数取 [Vizcom 视频 MCP](https://github.com/wilsonreal747/vizcom-mcp/blob/main/docs/ANIMATE.md) 及当前宿主 schema；更新已有节点时先回读版本。下载后查视频和音轨实际规格，按 [影片验收](film-qa.md) 择片。
