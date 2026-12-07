# 羽弦数学讲解

**版本：v0.2.0**　｜　[English](README.en.md)

镜像：[GitHub](https://github.com/Musicath/math-cos11)（主） · [GitCode](https://gitcode.com/musicath/math_cos11)（同步）

一个用于数学题讲解的 agent skill：分层展开、步骤标题自解释、解惑先问后答，默认输出可交互的 HTML。

## 内容

| 文件 | 说明 |
|---|---|
| `SKILL.md` | skill 本体（中文版：frontmatter + 规则 + 样例 + 清单 + 最小样式） |
| `SKILL.en.md` | 英文版（改名为 `SKILL.md` 即可安装） |

## 安装

### DSH / Claude 等支持 SKILL.md 的环境

把仓库放进扫描目录，例如：

```
~/.dsh/skills/math-cos11/SKILL.md
```

Claude Code 用 `~/.claude/skills/<name>/SKILL.md`，或打包 zip 上传。

### 聊天模型（DeepSeek、豆包、ChatGPT 网页）

没有 skill 加载机制，直接复制 `SKILL.md` 正文当提示词，末尾附题目即可。

## 用法

说 `用羽弦数学讲解讲这道题`，或直接贴题目。agent 环境会直接生成 `.html` 文件；聊天界面输出 HTML 代码，由你保存。

## 注意

- frontmatter 的 `name` 必须是 kebab-case（本例 `math-cos11`），目录名可以中文。
- HTML 输出的样式已经写在 SKILL.md 里，模型不需要额外的模板文件。

## License

本仓库内容采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授权，署名：羽弦。
