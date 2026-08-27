# MiniMax Spoken Video Prompt Skill

这是一个用于 Codex 的中文 AI 口播视频提示词 skill，主要面向 MiniMax、VGen 等视频生成平台。

它适合用来制作：

- 中文 AI 口播视频提示词
- 对标视频拆解和复刻
- 人物角色卡到首帧图的工作流
- 产品口播视频的一镜到底提示词
- 15 秒以内分段、首尾帧续接、台词时长匹配

## 核心流程

使用时，skill 会先引导你提供：

1. 对标视频或对标链接
2. 人物角色卡
3. 产品图片
4. 服装要求，最好提供参考图
5. 场景要求，最好提供参考图
6. 台词、直播话术或改写方向

新视频会先制作完整首帧图。首帧图没有完成和确认前，不会进入视频提示词阶段。

## 安装方式

朋友可以在 Codex 里让 Codex 执行：

```text
从 GitHub 安装这个 skill：https://github.com/YOUR_NAME/YOUR_REPO/tree/main/skills/minimax-spoken-video-prompt
```

或者使用 skill-installer 脚本：

```bash
python scripts/install-skill-from-github.py --repo YOUR_NAME/YOUR_REPO --path skills/minimax-spoken-video-prompt
```

把 `YOUR_NAME/YOUR_REPO` 换成实际 GitHub 仓库名。

## 调用示例

```text
用 minimax-spoken-video-prompt 帮我拆解这个对标视频，并生成一条 MiniMax 中文口播视频提示词。
```

```text
用 minimax-spoken-video-prompt 帮我先做首帧图，再写三段连续口播视频提示词。
```

## 仓库结构

```text
skills/
└── minimax-spoken-video-prompt/
    ├── SKILL.md
    └── references/
        └── prompt-template.md
```
