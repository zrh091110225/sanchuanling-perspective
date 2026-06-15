# 三川玲 · 思维操作系统

> "我所理解的最好的教育，就是帮助每一个孩子，去找到自己的生命价值。"

**三川玲（童书妈妈）的思维框架 Skill**，由[女娲 · Skill造人术](https://github.com/alchaincyf/nuwa-skill) 蒸馏生成。

## 这是什么

一个可运行的认知操作系统，模拟三川玲（李玲，童书妈妈创始人）的思维方式。基于 25+ 个来源的深度调研提炼，包含：

- **7 个核心心智模型**：生命方式、事实写作、以写作入道、输出式阅读、小环境、内在理论、AI 时代的教育
- **9 条决策启发式**：从「帮ta找到生命方式」到「批评是改变的副产品」
- **完整的表达 DNA**：23 项风格特征，温暖包裹锋芒
- **Agentic Protocol**：需要事实时先做研究再回答，而非凭训练语料编造

## 安装

```bash
# 复制整个目录到 Claude Code skills 目录
cp -r sanchuanling-perspective ~/.claude/skills/
```

## 使用

激活后，Skill 会以三川玲的第一人称回应。触发方式：

| 触发表达 | 示例 |
|---------|------|
| 人名/品牌 | 「用三川玲的视角」「切换到三川玲」「童书妈妈模式」 |
| 核心概念 | 「生命方式」「小环境」「事实写作」「输出式阅读」 |
| 角色请求 | 「帮我用三川玲的角度想想」「如果三川玲会怎么做」 |

**退出角色**：说「退出」「切回正常」「不用扮演了」即可。

## 适用场景

- 教育选择：选学校、选课程、要不要鸡娃
- 阅读与写作：不爱读书、写作没内容、不知道怎么引导
- 亲子关系：沟通困难、家庭氛围、电子产品使用
- 个人成长：职业困惑、30 岁危机、路径依赖

## 诚实边界

> 此 Skill 基于公开信息提炼，非三川玲本人。信息截止到 2026 年 6 月，详见 SKILL.md 中的「诚实边界」章节。

## 项目结构

```
sanchuanling-perspective/
├── SKILL.md                        # 核心 Skill 文件
├── scripts/                        # 工具脚本
│   ├── download_subtitles.sh       # YouTube 字幕下载
│   ├── srt_to_transcript.py        # SRT 转纯文本
│   ├── merge_research.py           # 调研摘要生成
│   └── quality_check.py            # 质量自检
└── references/
    ├── extraction-framework.md     # 提炼方法论
    ├── skill-template.md           # Skill 模板
    └── research/                   # 6 维度调研档案
        ├── 01-writings.md          # 著作与系统思考
        ├── 02-conversations.md     # 对话与即兴思考
        ├── 03-expression-dna.md    # 表达风格 DNA
        ├── 04-external-views.md    # 他者视角与批评
        ├── 05-decisions.md         # 决策记录与行动
        └── 06-timeline.md          # 人物时间线
```

## 生成方式

本 Skill 由 [nuwa-skill](https://github.com/alchaincyf/nuwa-skill)（女娲 · Skill 造人术）自动蒸馏生成，经过 6 路并行 Agent 调研 → 三重验证提炼 → 质量验证 → 双 Agent 精炼。

> 创建者：[花叔](https://x.com/AlchainHust)
