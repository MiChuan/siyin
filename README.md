# siyin（未音）

一个面向 AI 音乐生成的中文歌词提示词库。每首作品都是可直接投喂给 Suno、Udio 等平台的完整提示词：标题、风格描述与结构化歌词。

## 风格体系：Siyin Signature Style

`lyrics/` 下的 27 首作品共用一套统一的英文风格骨架。这套骨架从全部歌词中提炼而来，描述的是「未音」一贯的音乐气质：慢板、五声音阶、气声克制的人声、国风乐器与氛围铺底交织、大空间混响、留白与渐弱收尾。

### 统一骨架

```text
Siyin signature style, Chinese guofeng art-pop ballad, slow 60-78 BPM, pentatonic scale, breathy intimate vocals with restrained emotion, guzheng, dizi/xiao, guqin, pipa, erhu, soft piano and ambient string pads, spacious reverb, wide stereo image, minimalist arrangement with long instrumental breaks, ethereal wistful melancholy, fade-out ending into silence.
```

### 风格要素

| 维度 | 规范 |
| --- | --- |
| 速度 | 60–78 BPM，慢板为主，情绪高潮可临时提速 |
| 调式 | 五声音阶（pentatonic），偏商调、羽调的清冷色彩 |
| 人声 | 气声、低语式、克制不外放；男女声依曲目而定 |
| 乐器 | 古筝、古琴、竹笛/洞箫、琵琶、二胡、编钟、埙为主，钢琴与弦乐垫为辅 |
| 空间 | 大混响、宽立体声、乐器间大量留白 |
| 情绪 | 空灵、怅惘、哀而不伤、含蓄克制 |
| 收尾 | 渐弱淡出，以环境音或单件乐器留白结束 |

### 个性标签

统一骨架之后追加一句个性描述，保留每首歌独有的主题意象、人声性别、特殊编曲与速度微调。例如：

```text
Siyin signature style, ... fade-out ending into silence. Cold sorrowful farewell by the brook, 60-70 BPM, melancholic female vocals, guzheng, erhu and xiao, broken strings and parted lovers, flowing water motif.
```

个性标签的五个槽位：**速度与律动 → 人声 → 标志性乐器 → 情绪与意象 → 收尾方式**。

## 文件结构

每首歌词统一为三段式：

```text
[Title] 歌名

[Style]
<统一骨架> + <个性标签>

[Lyrics]
[Intro]
（演奏/环境提示）
[Verse 1]
...
[Chorus]
...
[Bridge]
...
[Outro]
...
```

`[Lyrics]` 内保留方括号段落标签与圆括号演奏提示，情绪提示可中英混用，歌词正文不做改动。

## 曲目

| 曲目 | 风格要点 |
| --- | --- |
| 楚人歌 | 楚辞求索，编钟战鼓，深沉男声，史诗感 |
| 春夜宴 | 月夜雅集，古琴编钟，婉转女声，哀而不伤 |
| 丹心 | 三字短句，繁华转战阵，悲壮 |
| 浮世三千，吾爱有三 | 空灵女声，温柔告白，78 BPM |
| 归潮 | 渡口等待，孤帆候鸟，含蓄惆怅 |
| 化情为囚 | 西风古渡，画地为牢，缓慢推进 |
| 化石 | 光阴河畔的顽石，大提琴与管弦，男声 |
| 江南韵 | 水墨江南，古筝二胡，空灵电影感 |
| 今夜月色真美 | 现代诗告白，钢琴主导，深情低语 |
| 锦水诀 | 锦水诀别，冷冽哀婉，女声 |
| 琉璃瞳 | 佛前红莲与轮回，细腻女声，宿命感 |
| 南风共酒 | 民谣摇滚，副歌爆发，戏腔高音，75 BPM |
| 山人语 | 禅意归隐，温暖空灵女声，极简鼓 |
| 山水一程 | 短句叠唱，山水重重，执念与诚 |
| 少年游 | 叙事民谣，尾奏碰杯与长叹，戏剧化爆发 |
| 石生花 | 暗色独立民谣，梦中梦，脆弱气声 |
| 藤蔓 | 宿命纠缠，钢琴弦乐，电影感 |
| 天落海 | 荒凉独白，木吉他与古筝，空旷混响 |
| 我化作行星绕着你旋转 | 宇宙意象，梦幻流行，宏大又私密 |
| 湘夫人 | 楚辞祭祀吟唱，65 BPM，商调式 |
| 燕歌行 | 魏晋乐府，古琴洞箫，无鼓无电子 |
| 一个不存在的人 | 虚无比喻，低语男声，极简留白 |
| 余烬 | 离别遗憾，钢琴弦乐，细腻克制 |
| 越人归客 | 山人归途，越人歌与桨声，温暖女声 |
| 转瞬 | 繁华易逝，朦胧氛围，拒绝恢弘编制 |
| 最后的诗 | 悲伤叙事，钢琴大提琴，念白穿插 |
| LOVE | 真诚告白，钢琴铺底，亲密耳语 |

## 使用方法

1. 从 `lyrics/` 中挑一首，直接把整个文件作为提示词提交给 AI 音乐平台。
2. `[Title]` 作为歌曲标题；`[Style]` 填入风格描述栏；`[Lyrics]` 作为歌词正文。
3. 若平台对提示词长度有限制，可保留统一骨架并删减个性标签中的修饰词。

## 诗文转歌词 Skill

项目内置 `.codebuddy/skills/siyin-poem-to-lyrics/`，用于把诗词、现代诗或散文改写为「未音风格」歌词，并自动生成配套的 `[Style]` 提示词。风格规则全部从本歌词库总结得出。
