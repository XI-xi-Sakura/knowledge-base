# AI 演示文稿工作流比较

## 摘要

依据本库工具清单，按交付格式和操作方式整理演示文稿制作路线。此页比较工作流需求，具体产品能力仍以原资料快照为限。

## 比较维度

| 路线 | 原资料中的例子 | 主要取舍 |
| --- | --- | --- |
| 制作与排版工作流 | PPT Master、Huashu Design、Kami、Dashi PPT Skill、GordenPPTSkill | 需核对模板、素材和原生元素导出程度 |
| 办公文件自动化 | OfficeCLI、GenOffice | 偏文件创建与编辑，仍需额外保证视觉质量 |
| 独立应用与 API | Presenton | 需要部署或接入，运行边界与单个 Skill 不同 |
| 图片式幻灯片 | Codex PPT Skill | 视觉成稿与逐元素编辑之间存在取舍 |
| 图片重建为 PPTX | Image to Editable PPT Skill | 面向已有图片或 PDF，复杂对象可能仍保留为图片 |

## 关键要点

- 先确定是否需要逐元素编辑，再确定交付 PPTX、HTML 还是图片式幻灯片。
- 检查字体、图片、图表和备注是否符合交付要求，不能仅凭文件扩展名判断“可编辑”。
- 原资料中的星标数、许可证和平台支持未注明统计日期；正式选型前需重新核验，此页不作当前推荐排序。

## 关联页面

- [AI 演示文稿工作流资料](../sources/ai-presentation-workflows.md)
- [AI 智能体工程总览](../overviews/ai-agent-engineering-map.md)

## 来源

- [AI 演示文稿工作流资料](../sources/ai-presentation-workflows.md)

## 更新时间

- 2026-12-12
