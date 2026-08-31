# humanizer

基于 Wikipedia "Signs of AI writing" 维护的 33 种 AI 写作模式（内容/语言/风格/沟通/填充五类）检测与改写。覆盖 em dash 滥用、Rule of Three、-ing 假深度、促销腔、AI 高频词、奉承语气等。draft→audit→final 三步改写，最终稿强制无 em/en dash，支持 Voice Calibration（用户写作样本驱动个性化）。MIT 协议，跨 agent harness（Claude Code / Codex / Cursor）。

| 项 | 内容 |
| --- | --- |
| 分类 | 纯AI |
| 领域 | AI 写作检测与改写 |
| 来源 | [blader/humanizer](https://github.com/blader/humanizer) |
| 收录日期 | 2026-06-24 |

## 文件

- `SKILL.md`：skill 主文件，可直接放入 Agent 的 skills 目录使用。
