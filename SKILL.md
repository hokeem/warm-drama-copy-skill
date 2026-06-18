---
name: warm-family-drama-copy
description: 当用户要把抖音、小红书、快手、TikTok 等短视频外链拆成温情短剧，并且希望先走 v3 分析、再出标准化脚本、最后做改编脚本时使用。适用于亲情、怀旧、遗憾补偿、老人、小孩、回乡、旧屋、赶集、吃饭、看病、告别等温情题材短视频。
---

# 温情短剧复制 Skill

把一个短视频外链，稳定转成两类产物：

1. `分析脚本`
   用于还原视频的真实内容、情绪结构、核心爆点、可替换部分。
2. `改编脚本`
   用于基于同一机制做短剧重写，不贴着原视频复述。

默认优先走本地 `video-analysis-v3`。如果 Gemini 视频理解被地区或接口限制拦住，就按 fallback 链路继续，不要停在报错。

## 触发条件

当用户出现这些意图时使用：

- “参考这个视频做温情短剧”
- “走 v3 分析一下，再出脚本”
- “先拆视频，再改编成短剧”
- “把这个外链做成亲情/怀旧/治愈短剧”
- “按那个标准化脚本模式输出”

## 输出目标

每次至少产出这些文件：

- `source.mp4`
- `source_metadata.json`
- `script_table.html`
- `analysis_result.json`
- `standard_script.docx`
- `standard_script.txt`
- `adapted_script.docx`
- `adapted_script.txt`

## 默认交付规则

默认给用户看的最终交付，只保留这些文件：

- `script_table.html`
- `standard_script.docx`
- `adapted_script.docx`

其余文件默认视为过程产物：

- 除非用户明确要看
- 或者当前任务需要排查下载损坏、转录残缺、Gemini 失败
- 否则不要主动打包给用户

如果要放到桌面交付文件夹，优先按“一个视频一个子文件夹”的方式整理，并把文件名改成更直观的中文：

- `视频分析.html`
- `复制脚本.docx`
- `改编脚本.docx`

如果中途发生下载损坏、音频残缺、Gemini 不可用，要保留中间诊断产物，至少包括：

- `transcript_chunked.txt`
- `check_contact_sheet.jpg`
- `segment_pairs.jpg`

## 核心原则

### 1. 不要直接信旧下载文件

如果用户已经提供了旧的 `video.mp4`，也不要默认它是好的。

先检查：

- 时长是否正常
- 音频时长是否接近视频时长
- 抽帧后是否大面积冻帧
- ffmpeg 解码是否大量报 `partial file` / `Invalid NAL unit size`

只要发现这些问题，就重新走下载。

### 2. 优先走 v3，不行就走 v3 fallback

标准顺序：

1. 用 `video-analysis-v3/scripts/download_video.py` 下载或解析外链
2. 尝试 `auto_analyze.py` 或 `gemini_video_observe.py`
3. 如果 Gemini 返回 `User location is not supported for the API use.` 或同类阻塞：
   不要停
4. 改走 `fallback-frame-analysis`

fallback 最少做这些事：

- 重下源视频，优先 `yt-dlp`
- 校验新视频是否正常
- 抽完整音频
- 按 20-30 秒小块做 Whisper 转录
- 抽全片关键帧和分段首尾帧
- 基于“画面 + 转录 + v3 的故事框架”手工或半手工重建 `analysis_result.json`
- 用 v3 自带 `render_script_table.py` 输出 `script_table.html`

### 3. 温情题材不要只做剧情复述

最终分析必须明确这几个层次：

- 表层事件：发生了什么
- 情绪递进：好奇、轻松、温暖、补偿、亏欠、告别
- 深层机制：为什么打人
- 核心爆点：为什么能打中人
- 可替换部分：人物、场景、入口、补偿动作、结尾落点

### 4. 标准脚本和改编脚本是两回事

必须产出两版：

#### A. `standard_script`

用途：基于分析结果，把原视频结构整理成标准化脚本格式。

特点：

- 更贴近原视频
- 保留原故事段落
- 用于拆解、提炼、给团队看母本

#### B. `adapted_script`

用途：基于 `可替换部分` 做真正改编。

特点：

- 不能只是复述原视频
- 允许替换亲人对象、场景、时空入口、补偿事件、结尾明牌
- 保留同一情绪机制和传播机制

## 标准工作流

### 步骤 1：下载和验源

优先命令：

```bash
PATH='/Users/hokeem/Library/Python/3.9/bin:$PATH' /usr/bin/python3 '/Users/hokeem/Documents/New project/skills/video-analysis-v3/scripts/download_video.py' '<外链>' --out '<输出目录>'
```

检查：

- `source.mp4` 是否成功生成
- `source_metadata.json` 是否写出
- 视频时长、音频时长、抽帧表现是否合理

如果旧源文件坏而新文件正常，后续一律以新文件为准。

### 步骤 2：尝试 v3 原生分析

优先命令：

```bash
python3 '/Users/hokeem/Documents/New project/skills/video-analysis-v3/auto_analyze.py' '<source.mp4 或外链>' --out '<输出目录>' --api-key '<GOOGLE_API_KEY>'
```

如果 Gemini 成功：

- 直接使用 `analysis_result.json`
- 继续渲染 `script_table.html`

如果 Gemini 失败：

- 记录失败信息
- 继续 fallback，不要停

### 步骤 3：fallback 音频与画面重建

#### 3.1 分块转录

不要整段直接丢 Whisper。

推荐参数：

- chunk: `25s`
- overlap: `1.5s`

输出：

- `transcript_chunks.json`
- `transcript_chunked.txt`

#### 3.2 粗验关键帧

先抽全片检查帧：

- `0s`
- `10s`
- `20s`
- ...
- `结尾`

合成：

- `check_contact_sheet.jpg`

如果整片几乎同帧，说明源文件损坏，不要继续分析旧文件。

#### 3.3 分段首尾帧

根据转录和剧情变化切段，抽每段：

- 首帧
- 尾帧

合成：

- `segment_pairs.jpg`

### 步骤 4：构建分析结果

分析必须遵守 v3 的故事框架。必要时读：

- [references/workflow-notes.md](references/workflow-notes.md)

`analysis_result.json` 至少要包含：

- `whole_video_summary`
- `humor_mechanism`
- `story_analysis.genre_guess`
- `story_analysis.confirmed_facts`
- `story_analysis.core_points`
- `story_analysis.replaceable_parts`
- `synthesized_segments`

温情视频尤其要写清：

- “为什么此刻才后悔”
- “补偿动作为什么能成立”
- “为什么结尾会打中人”

### 步骤 5：输出分析页

优先复用 v3 自带渲染器：

```bash
python3 '/Users/hokeem/Documents/New project/skills/video-analysis-v3/scripts/render_script_table.py' '<analysis_result.json>' --metadata '<source_metadata.json>' --frames '<selected_frames>' --out '<script_table.html>'
```

### 步骤 6：输出标准化脚本

按旧 skill 的标准化脚本格式输出：

- `剧名`
- `整体剧情概括`
- `第一集`
- `1-1 日/内外 场景`
- `△画面描述`
- `旁白/对白`
- `【角色分析】`
- `【教育意义/文化价值】`
- `【核心爆点】`
- `【可替换部分】`
- `【技术参数】`

注意：

- `standard_script` 偏母本整理
- 不要过度改写原故事

### 步骤 7：输出改编脚本

改编时优先替换这些元素：

- `亲人对象`
- `补偿动作`
- `时空入口`
- `地点`
- `情绪落点`

但要保留这些不变：

- “迟到的补偿”
- “日常动作比宏大告白更伤人”
- “最后一句要把整条视频的真实遗憾捅穿”

## 从复制脚本到改编脚本的关键流程

从 `复制脚本` 进入 `改编脚本` 时，优先遵守这 3 条：

### 1. 先看懂故事骨架，再改表面

不要一上来就改人物、场景、对白。

先确认：

- 这个故事真正靠哪几件事成立
- 事件顺序是什么
- 情绪怎么递进
- 哪里是爆点
- 哪里是结尾回收

只有骨架稳定，改编才不会跑偏。

### 2. 每一场、每一句都要有作用

每场戏都要知道自己在干什么，比如：

- 建立
- 试探
- 推进
- 反转
- 回收

每句台词都要能回答：

- 为什么现在说这句
- 这句在回应什么
- 这句说完，场上变化了什么

没有作用的场和台词，优先删。

### 3. 改编先换外壳，不先换结构

优先替换：

- 人物身份
- 场景
- 道具
- 具体动作

尽量不要先改：

- 关系逻辑
- 事件顺序
- 情绪峰值位置

先做“同结构改写”，再做更自由的改写。

### 步骤 8：整理最终交付

默认不要把所有过程文件都交出去。

最终交付时：

1. 保留 `script_table.html`
2. 保留 `standard_script.docx`
3. 保留 `adapted_script.docx`
4. 如需桌面打包，按视频分别建子文件夹
5. 文件名优先改成：
   - `视频分析.html`
   - `复制脚本.docx`
   - `改编脚本.docx`

只有在用户明确要求“过程产物”或“诊断文件”时，才额外附带：

- `analysis_result.json`
- `transcript_chunked.txt`
- `check_contact_sheet.jpg`
- `source_metadata.json`

改编脚本正文应更像可拍短剧，而不是分析稿。

## 推荐改编模板

对温情题材，优先从以下变量里替换：

- `奶奶/外婆` -> `爷爷/外公/父亲/母亲/启蒙老师`
- `买药/提醒复查` -> `陪看病/修家电/送衣服/补过生日/拍合照`
- `旧照片` -> `旧录音/旧电话/旧围裙/旧车票/旧课本`
- `回老屋` -> `回集市/回学校/回老站台/回旧诊所`
- `我欠你太多` -> `还没来得及好好爱你 / 这次换我记住你说的话`

## 最终交付给用户时怎么说

优先给这几样：

- 分析页 `script_table.html`
- 标准脚本 `standard_script.docx`
- 改编脚本 `adapted_script.docx`

如果用户质疑分析质量，优先先解释：

1. 源文件是否损坏
2. Gemini 是否被地区限制拦住
3. fallback 是否已接管
4. 转录和抽帧证据是否完整

不要空口解释，要把中间产物路径给用户。
