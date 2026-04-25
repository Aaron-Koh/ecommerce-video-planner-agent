# Ecommerce Video Planner Agent

电商视频全案策划 Agent。该项目通过一个主控 Agent 编排多个专业子 Agent，从产品图片和基础产品信息出发，生成电商短视频策划所需的视觉分析、市场情报、卖点策略、分镜脚本和拍摄清单。

## 项目定位

该仓库不是传统应用代码仓库，而是一个 Claude/Codex Agent 工作流配置仓库，核心内容位于 `.claude/`：

- `.claude/CLAUDE.md`：主控 Agent，负责接收用户输入、调度子 Agent、校验输出并整合最终策划案。
- `.claude/agents/`：四个专业子 Agent 的角色、输入、输出和工作框架。
- `.claude/skills/ecommerce-video-planner/`：电商视频策划 Skill 入口，以及支持各子 Agent 的工具型参考 Skills。

## Agent 架构

| Agent | 职责 | 主要输出 |
| --- | --- | --- |
| `CLAUDE.md` | 电商视频策划总监，负责全流程调度与最终整合 | 《电商视频策划案》 |
| `visual-analyst-agent` | 解析产品图片，提取视觉特征和视觉卖点 | 《产品视觉特征报告》 |
| `market-researcher-agent` | 调研竞品、用户痛点、行业趋势和平台内容格式 | 《电商情报分析报告》 |
| `selling-point-manager-agent` | 结合视觉特征和市场情报，提炼分层卖点 | 《卖点策划方案》 |
| `script-director-agent` | 将卖点策略转化为分镜脚本和拍摄执行清单 | 《视频脚本与拍摄清单》 |

## 工作流程

1. 用户提供产品图片、产品名称、目标平台、目标市场和补充信息。
2. 主控 Agent 调度 `visual-analyst-agent` 输出产品视觉特征报告。
3. 主控 Agent 调度 `market-researcher-agent` 输出市场情报分析报告。
4. 主控 Agent 调度 `selling-point-manager-agent` 输出核心卖点、差异化卖点和情感化卖点。
5. 主控 Agent 调度 `script-director-agent` 输出视频脚本、分镜和拍摄清单。
6. 主控 Agent 汇总所有子 Agent 结果，生成完整电商视频策划案。

## 目录结构

```text
.
├── .claude/
│   ├── CLAUDE.md
│   ├── agents/
│   │   ├── market-researcher-agent.md
│   │   ├── script-director-agent.md
│   │   ├── selling-point-manager-agent.md
│   │   └── visual-analyst-agent.md
│   └── skills/
│       └── ecommerce-video-planner/
│           ├── SKILL.md
│           └── references/
│               └── skills/
│                   ├── skill_1_image_analyzer.md
│                   ├── skill_2_keyword_searcher.md
│                   ├── skill_3_data_integrator.md
│                   ├── skill_4_selling_point_generator.md
│                   └── skill_5_script_writer.md
├── output/          # 本地运行生成的策划案，默认不提交
├── temp_images/     # 本地测试图片和临时图片，默认不提交
├── .gitignore
└── README.md
```

## 使用方式

在支持 `.claude/` 项目配置的 Agent 环境中打开本仓库，然后向 Agent 提供以下信息：

- 产品图片：1 张或多张清晰产品图。
- 产品名称：例如安全鞋、便携榨汁杯、户外露营灯。
- 目标平台：TikTok、Amazon、Shopify、Instagram、淘宝、小红书等。
- 目标市场：例如美国、日本、东南亚、欧洲。
- 可选补充：竞品链接、价格区间、品牌定位、视频风格偏好。

推荐提示词：

```text
请使用 ecommerce-video-planner-agent 为这个产品生成一份电商视频策划案。

产品名称：
目标平台：
目标市场：
视频风格偏好：
竞品参考：
产品图片：
```

## 输出物

默认输出到 `output/` 目录，通常包含：

- `01_产品视觉特征报告_*.md`
- `02_电商情报分析报告_*.md`
- `03_卖点策划方案_*.md`
- `04_视频脚本与拍摄清单_*.md`
- `电商视频策划案_*.md`

这些文件属于运行结果，默认不纳入 Git 提交。需要分享具体案例时，可以手动选择性添加。

## 维护说明

- 修改主流程时，优先更新 `.claude/CLAUDE.md`。
- 修改单个岗位能力时，优先更新 `.claude/agents/*.md`。
- 修改可复用工具型方法时，优先更新 `.claude/skills/ecommerce-video-planner/references/skills/*.md`。
- `.claude/settings.local.json` 只保存本机权限设置，不应提交。
- `output/` 和 `temp_images/` 用于本地运行，不应作为默认仓库内容提交。

