<p align="center">
  <img src="./light.svg" alt="skills.video logo" width="320" />
</p>

# ai-skills

A collection of skills for the `skills.video` Open Platform API.
This repository is built specifically to provide reusable `skills.video` skills.

[中文说明](./README.zh-CN.md)

Currently included:

- `ai-image`
- `ai-video`

## Install

```bash
npx skills add skills-video/skills
```

## First-time API key setup

Before first API call:

1. Obtain an API key at `https://skills.video/dashboard/developer`.
2. Configure `SKILLS_VIDEO_API_KEY`.

Preferred OpenClaw setup:

- Open the skill settings for `ai-image` or `ai-video`.
- Add an environment variable named `SKILLS_VIDEO_API_KEY`.
- Paste the API key as its value.

Equivalent config shape:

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

Other valid ways to provide the key:

- Shell:

```bash
export SKILLS_VIDEO_API_KEY="<YOUR_API_KEY>"
```

- Persist for zsh:

```bash
echo 'export SKILLS_VIDEO_API_KEY="<YOUR_API_KEY>"' >> ~/.zshrc
source ~/.zshrc
```

- Tool-specific env config: any runtime that injects `SKILLS_VIDEO_API_KEY`.

## Usage

### Handle insufficient credits during calls

If an API call fails and you suspect low credits, You can check current balance with:

```bash
curl -X GET "https://open.skills.video/api/v1/credits" \
  -H "Authorization: Bearer $SKILLS_VIDEO_API_KEY"
```

### Invoke skills in Codex

- `Use $ai-image to ...`
- `Use $ai-video to ...`
