<p align="center">
  <img src="./light.svg" alt="skills.video logo" width="320" />
</p>

# video-skills

这是一个面向 `skills.video` Open Platform API 的 skills 集合仓库。
仓库目标是为 `skills.video` 提供可复用、可直接调用的技能能力。

[English README](./README.md)

当前包含：

- `ai-video`
- `ai-image`

## 安装

```bash
npx skills add skills-video/skills
```

## 首次配置 API Key

首次调用前，请先完成以下步骤：

1. 在 `https://skills.video/dashboard/developer` 获取 API Key。
2. 配置 `SKILLS_VIDEO_API_KEY`。

推荐 OpenClaw 配置方式：

- 打开 `ai-image` 或 `ai-video` 的技能设置页。
- 新增环境变量 `SKILLS_VIDEO_API_KEY`。
- 将 API Key 粘贴为该变量值。

等价配置结构：

```json
{
  "skills": {
    "entries": {
      "ai-image": {
        "enabled": true,
        "env": {
          "SKILLS_VIDEO_API_KEY": "your_api_key_here"
        }
      },
      "ai-video": {
        "enabled": true,
        "env": {
          "SKILLS_VIDEO_API_KEY": "your_api_key_here"
        }
      }
    }
  }
}
```

其他可用方式：

- Shell：

```bash
export SKILLS_VIDEO_API_KEY="<YOUR_API_KEY>"
```

- 持久化到 zsh：

```bash
echo 'export SKILLS_VIDEO_API_KEY="<YOUR_API_KEY>"' >> ~/.zshrc
source ~/.zshrc
```

- 运行时注入：任何可注入 `SKILLS_VIDEO_API_KEY` 的工具级环境配置。

## 使用方式

### 调用时遇到额度不足

如果 API 调用失败且怀疑是额度不足，可以用下面命令查询当前额度：

```bash
curl -X GET "https://open.skills.video/api/v1/credits" \
  -H "Authorization: Bearer $SKILLS_VIDEO_API_KEY"
```

### 在 Codex 中调用技能

- `Use $ai-image to ...`
- `Use $ai-video to ...`
