---
name: siyin-poem-to-lyrics
description: Use when turning a poem, classical Chinese verse, or prose passage into singable Chinese lyrics, especially for guofeng songs with Suno or Udio, or when a Siyin-style [Style] prompt is needed. Triggers include 诗词改歌词, 诗文入歌, 国风歌词, 未音风格.
---

# Siyin Poem-to-Lyrics

## Overview

把诗文（古诗词、现代诗、散文片段）改写为可演唱的中文歌词，并生成配套的「未音风格」英文 `[Style]` 提示词。核心原则：保留原作意象与情绪，按歌词的呼吸重组句子；风格提示词一律用统一骨架加个性标签，不另起炉灶。

## When to Use

- 用户给出诗词、古文或散文，要求改成歌词
- 用户要求「按未音风格写歌」「国风歌词」「诗词入歌」
- 为已有歌词补齐或规范化 `[Style]` 提示词
- 用 Suno、Udio 等工具生成国风歌曲前的提示词准备

### When NOT to use

- 纯赏析、翻译、注释诗文，不涉及改写
- 用户明确要求摇滚、电子、说唱等且不套用未音风格

## The Siyin Signature Style

统一骨架必须原样置于每个 `[Style]` 段开头：

```text
Siyin signature style, Chinese guofeng art-pop ballad, slow 60-78 BPM, pentatonic scale, breathy intimate vocals with restrained emotion, guzheng, dizi/xiao, guqin, pipa, erhu, soft piano and ambient string pads, spacious reverb, wide stereo image, minimalist arrangement with long instrumental breaks, ethereal wistful melancholy, fade-out ending into silence.
```

| 维度 | 约束 |
| --- | --- |
| 速度 | 60–78 BPM，慢板为主，高潮可临时提速 |
| 调式 | 五声音阶，偏商调、羽调的清冷色彩 |
| 人声 | 气声、低语式、克制不外放 |
| 乐器 | 古筝、古琴、竹笛/洞箫、琵琶、二胡、编钟、埙为主，钢琴与弦乐垫为辅 |
| 空间 | 大混响、宽立体声、乐器间大量留白 |
| 情绪 | 空灵、怅惘、哀而不伤、含蓄克制 |
| 收尾 | 渐弱淡出，以环境音或单件乐器留白结束 |

## Workflow

1. **提取内核**：读原作，写下核心情绪、意象群、叙事视角、可保留的原句。
2. **定题标签**：从 `style-reference.md` 选 3–5 个意象，定人声性别与速度。
3. **定 hook**：选一句最能概括情绪的原句或新句作为重复句，安排在 `[Chorus]` 与 `[Outro]`。
4. **改写句子**：拆成四字、五言、七言短句；对仗、叠字、复沓优先；古诗词名句原样保留。
5. **排布结构**：按下述模板安排段落，短篇可省略 `[Pre-Chorus]` 或 `[Interlude]`，但 `[Verse]`、`[Chorus]`、`[Outro]` 不可省。
6. **写风格提示词**：统一骨架 + 按五个槽位写的个性标签。
7. **自检**：骨架是否原样、句子是否可唱、情绪是否克制、结尾是否留白。

## Song Structure Template

```text
[Title] 歌名

[Style]
Siyin signature style, ... <个性标签>

[Lyrics]
[Intro]
（器乐与环境音提示）

[Verse 1]
...

[Pre-Chorus]
...

[Chorus]
...

[Interlude]
（间奏提示）

[Verse 2]
...

[Bridge]
...

[Final Chorus]
...

[Outro]
（渐弱留白提示）
```

## Lyrical Craft

- **句式**：四字、五言、七言为主，长短句交错；避免散文化长句。
- **对仗**：相邻两句结构对称，如「天地为万物逆旅 / 光阴为百代过客」。
- **顶针复沓**：叠字制造咏叹感，如「一程 一程」「等 再等 再等等」。
- **意象优先**：用月、水、秋风、落叶、孤舟、江、山海、星辰、红尘、浮生、梦承载情绪，少用直白抒情。
- **留白**：段落末尾与全曲结尾留气口，渐弱至环境音或单件乐器。
- **原句保留**：古诗词名句优先原样保留，作为 hook。

## Style Prompt Recipe

个性标签按五个槽位依次写出，逗号连接，接在统一骨架之后：

1. **速度与律动**：`60-70 BPM`, `slow-mid tempo`
2. **人声**：`melancholic female vocals`, `deep male ancient-style vocals`
3. **标志性乐器**：`guqin harmonics and bianzhong chime`, `cello and cinematic strings`
4. **情绪与意象**：`fatalistic restraint`, `moonlit garden banquet`
5. **收尾方式**：`fading flute solo`, `water drops and wind chimes fade out`

## Example

输入：王维《山居秋暝》

```text
[Title] 山居秋暝

[Style]
Siyin signature style, Chinese guofeng art-pop ballad, slow 60-78 BPM, pentatonic scale, breathy intimate vocals with restrained emotion, guzheng, dizi/xiao, guqin, pipa, erhu, soft piano and ambient string pads, spacious reverb, wide stereo image, minimalist arrangement with long instrumental breaks, ethereal wistful melancholy, fade-out ending into silence. Quiet autumn mountain rain, 66 BPM, gentle female vocals, guqin and dizi with soft pipa, moonlight over pines and clear streams, serene and slightly wistful, fading into water ambience.

[Lyrics]
[Intro]
（雨声渐歇，古琴泛音与竹笛轻入）

[Verse 1]
空山新雨 洗尽秋声
晚来天气 一派清冷
明月松间 照过千年
清泉石上 流到如今

[Chorus]
竹喧归浣女
莲动下渔舟
随意春芳歇
王孙自可留

[Verse 2]
竹喧归浣女
莲动下渔舟
随意春芳歇
王孙自可留

[Outro]
明月松间照
清泉石上流
（水声渐远，竹笛一缕渐弱）
```

## Common Mistakes

| 错误 | 修正 |
| --- | --- |
| 把诗文原样照搬，不顾演唱节奏 | 拆成四/五/七言短句，安排 hook 与重复 |
| `[Style]` 中英混杂或自造骨架 | 骨架原样保留，个性标签全英文 |
| 直白抒情替代意象 | 用月、水、秋风、孤舟等意象承载情绪 |
| 结尾停在陈述句 | 渐弱、留白、环境音收尾 |
| 忽略段落标签 | 保留 `[Verse]` `[Chorus]` `[Outro]` 方括号标签 |
| 情绪过于昂扬 | 维持哀而不伤、含蓄克制，避免恢弘编制 |

## Reference

意象词库、常用句式与二次创作手法见 `style-reference.md`。
