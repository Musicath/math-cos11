# 羽弦数学讲解

一个用于数学题讲解的 agent skill：分层展开、步骤标题自解释、解惑先问后答、结尾可选拓展与自测。

## 内容

| 文件 | 说明 |
|---|---|
| `SKILL.md` | skill 本体（frontmatter + 规则 + 样例 + 验收清单） |
| `references/template.html` | 可交互 HTML 模板（样式已调好，替换占位内容即可） |

## 安装

### DSH / Claude 等支持 SKILL.md 的环境

把仓库放进扫描目录，例如：

```
~/.dsh/skills/羽弦数学讲解/SKILL.md
```

Claude Code 用 `~/.claude/skills/<name>/SKILL.md`，或打包 zip 上传。

### 聊天模型（DeepSeek、豆包、ChatGPT 网页）

这些产品没有 skill 加载机制，直接复制 `SKILL.md` 正文当提示词，末尾附题目即可。

## 用法

说"用羽弦数学讲解讲这道题"，或直接贴题目。

## 输出形态

1. 可交互 HTML（默认）
2. Markdown `<details>`
3. 两级缩进纯文本

## 注意

- frontmatter 的 `name` 必须是 kebab-case（本例 `yuxian-math-explainer`），目录名可以中文。
- `references/` 下的文件不会自动加载，模型按需读取。