# style-concise-skill

把回答压到最短的「简洁风格」表达规范，打包成一个可移植的 Skill（`SKILL.md`）。

## 这是什么

一份纯 Markdown 的表达规范：加载后只改变**叙述方式**（先给结论、短段落、去掉过渡与收尾），**不改变任何业务动作**——该取数取数、该跑测试跑测试、该生成文件生成文件。

核心内容见 [SKILL.md](SKILL.md)。

## 用法

### 支持 Agent Skills 的运行环境（Claude Code 等）

放进任意 skills 目录，目录名与 skill 名一致：

```sh
# 用户级
mkdir -p ~/.claude/skills/style-concise
curl -fsSL https://raw.githubusercontent.com/bd233/style-concise-skill/main/SKILL.md \
  -o ~/.claude/skills/style-concise/SKILL.md

# 项目级：放到 <repo>/.claude/skills/style-concise/SKILL.md
```

之后用触发词唤起：

```text
简洁点 / 别废话 / 直接说结论 / 简短回答 / 一句话说完 / 少铺垫 / concise
```

退出：说「恢复正常风格 / 不用简洁了 / 详细说说」。

### 不读取 SKILL.md 的环境

直接把这行塞进系统提示 / 自定义指令 / 项目规则文件：

```text
SKILL.md 的正文内容（frontmatter 之后的部分）
```

frontmatter 只是元数据，正文才是模型指令，可以单独使用。

## 规则速览

1. 先给答案，不写开场白
2. 短段落 + 列表，能一行就别写成段
3. 只留结论与必要理由，不复述、不加过渡
4. 代码 / 命令 / 表格优先于散文
5. 写完即止，不加总结性收尾（除非明确要求）
6. 语言跟随用户提问语言
7. 不确定的一句话说完，不写三段免责

报告、复盘类任务如自带章节模板，结构优先，只在模板之外的说明部分收简。

## 来源与归属

本 skill **派生自** [PerryLink/dsh-output-styles](https://github.com/PerryLink/dsh-output-styles)（DSH 插件，Apache-2.0）里的 `concise` 输出风格：把插件的 `styles/*.md` 风格规范重写成独立 Skill 文件，并补充了触发条件、与业务技能协作、退出机制等说明。

区别：

| | dsh-output-styles | 本仓库 |
|---|---|---|
| 形态 | DSH 插件（`/style` 命令 + 系统提示注入 + 渲染器） | 单个 `SKILL.md` |
| 运行环境 | 仅 DeepSeek Harness | 任意支持 Agent Skills 的环境，或手工贴进系统提示 |
| 能力范围 | 六种内置风格、会话级持久化、`/transcript` 导出、按工具规则 | 只有 `concise` 一种风格 |
| 更新方式 | `dsh plugin add` 升级 | `git pull` 或重新下载 |

**在 DSH 上直接用上游插件，别用本仓库。** 插件版有会话持久化、热切换和 `/style off`，本仓库只是给非 DSH 环境的一个移植。

## License

本仓库代码与文档以 [MIT](LICENSE) 发布；派生自 Apache-2.0 的上游项目，原始项目版权归 dsh-output-styles contributors。
