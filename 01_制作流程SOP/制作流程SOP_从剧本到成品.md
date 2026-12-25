# 《404室的毛茸茸们》制作流程 SOP —— 从剧本到成品

> 这份文档记录第 1–6 集实际走通的全流程、脚本、参数和踩过的坑。
> 目的：下次接手做后面的剧（第 7 集起）时，照着就能复现，不用回头翻聊天记录。
> 编写日期：2026-11-21。文中「事实」是可核对的脚本/参数，「提醒」是经验教训。

---

## 0. 一条流水线总览

```
①创作剧本/分镜/提示词(WD)
        ↓
②四角色定妆照(锁外形) → 放素材库
        ↓
③ComfyUI H3 逐镜出片(1024×768,按镜头秒数,每镜清显存)
        ↓
④片头卡3s + 镜头顺序拼接 → 完整成片/(未超分)
        ↓
⑤×2 超分 → 完整成片_超分/(2048×1536)
        ↓
⑥从剧本提台词+按实测镜长排轴 → 烧录字幕 → 完整成片_超分_字幕/
        ↓
⑦原生音轨 B版精修(不换声/不加BGM) → 完整成片_最终/
        ↓
⑧按序编号归档 → 抖音发布_合集/ + 桌面作品集
```

每阶段的输入/输出目录固定，**下一步只读上一步的产物，不覆盖源片**。这是能回退、能重做的关键。

---

## 1. 路径与环境（事实）

| 用途 | 路径 |
|---|---|
| 主工作区 | `E:\wokrcunchu\2026-11-19-10-10-33` |
| ComfyUI 出片脚本 | `E:\ComfyUI-H3\_moryu_batch.py`、`_moryu_aicg.py`、`h3_long_video.py` |
| 出片原始输出 | `D:\Comfy-Desktop\ComfyUI-Shared\output\video\` |
| 一键配置 JSON | `D:\Comfy-Desktop\ComfyUI-Installs\ComfyUI\ComfyUI\user\default\workflows\AICG3D_v1.0.0_外挂低显存_大模型高质量_SOL解码器.json` |
| 定妆照素材 | 工作区 `AICG3D_素材库\char_*.png` |
| 精修 Python 环境 | `E:\ResembleEnhance-venv`（装了 `pedalboard 0.9.26`） |
| 超分脚本 | `E:\ComfyUI-H3\h3_upscale.py`（realesr-animevideov3 ×2） |
| 桌面作品集 | `C:\Users\LEE\Desktop\404室的毛茸茸们-制作资产` |

**阶段产物目录**（都在主工作区，逐级生成）：

`完整成片/` → `完整成片_超分/` → `完整成片_超分_字幕/` → `完整成片_最终/`

另外：`字幕/`（ASS+SRT）、`抖音发布_合集/`（编号成品+发布说明）。

---

## 2. 阶段一：创作与资产

- 故事/剧本/分镜/提示词：见 `01_Word文档`、`02_MD源文件`。
- 全剧规划 12 集，**第 1–6 集已做成片**，第 7–12 集提示词已写（`H3出片提示词_..._第7-9集.md`、`第10-12集.md`），尚未出片。
- 四角色定妆照（锁外形，唯一来源）：

| 角色 | 动物 | 定妆照 | 提示词指代 |
|---|---|---|---|
| 团子 | 垂耳兔 | `char_tuanzi_01.png` | `<Picture 1>` |
| 阿柴 | 柴犬 | `char_achai_01.png` | `<Picture 2>` |
| 小满 | 橘猫 | `char_xiaoman_01.png` | `<Picture 3>` |
| 老杜 | 雪纳瑞 | `char_laodu_01.png` | `<Picture 4>` |

**提醒（用户铁律）**：长相只在定妆照里锁一次，镜头提示词里**不写任何外形词**（脸型、胖瘦、眼镜、"像谁"）。一镜可挂多张定妆照（多角色同框时各挂各的，最多 5 张）。构图/机位/光位只用文字描述。

---

## 3. 阶段二：ComfyUI 逐镜出片（最关键的铁律）

脚本：`_moryu_batch.py` / `_moryu_aicg.py`。逐镜提交到 ComfyUI，等待出片，每镜后清显存内存。

### 3.1 用户固定配置（不改，改了就偏）

| 节点 | 类 | 参数 |
|---|---|---|
| 304 | UNETLoader | `MiniMax\minimax_h3_hybrid_fl2va_ref2va-int8.safetensors` |
| 305 | LoraLoaderModelOnly | **`pika_h3_flex_fl2va_v1_bf16.safetensors`**（用户指定 Pika，无子目录前缀），strength **1.0** — 2026-11-21 纠错定稿，勿用 turbo4step |
| 306 | LoraLoaderModelOnly | `minimax\风格lora\h3-realism-people-t2v-i2v-r2v照片级真实人物，触发r34l1sm.safetensors`，strength **0.5** |
| 307 | MiniMaxChunkFeedForward | chunks 2, seq_threshold 4096 |
| 308 | MiniMaxLowVRAMAttention | head_chunks 4 |
| 310 | CLIPLoader | `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors`，type minimax |
| 311 | VAELoader（视频） | **`minimax_h3_sol_vae_fp16.safetensors`** |
| 312 | VAELoader（音频） | `minimax_h3_audio_vae_fp32.safetensors` |
| 309 | MiniMaxH3EasyModelAdapter | 串起 310/311/312/308 |
| 193 | MiniMaxH3EasyMediaLoader | 挂对应镜头需要的定妆照 |
| 2 | MiniMaxH3Easy | mode reference，1024×768，fps 24，seconds = 该镜文档秒数 |
| 303 | RenderAdvanced | euler / simple，steps 8，denoise 1.0 |
| 12 | SaveVideo | filename_prefix 按集/镜编号 |

**四条硬规矩（踩过坑）**：
1. **视频 VAE 必须是 SOL**（311 节点 `minimax_h3_sol_vae_fp16`）。曾用成普通 video_vae，全片废，已修。
2. **风格 Lora（306）要加**，strength 0.5，不能漏。
3. **文本编码器/主干/Lora 一律按用户配置**，不要自作主张"优化"或换模型。
   - **305 加速 Lora 必须是 `pika_h3_flex_fl2va_v1_bf16.safetensors`（Pika 那条，无子目录前缀）**。2026-11-21 已纠错过一次（第7-12集误抄 turbo4step），2026-11-23 第二季又误抄一次。historical 脚本 `_moryu_batch.py` 头注释仍写 turbo4step 是旧值，**以本条为准**。风格 Lora(306) 0.5 保留、steps=8 不变。
4. **时长按镜头文档来，不是固定 3 秒**。每镜读 `s["secs"]` 传给 seconds。帧数换算：`round((秒×24−5)/17)×17+5`（5s→124 帧，6s→141，7s→175，8s→192）。稍超 8 秒没事，别超 9 秒。

### 3.2 每镜后清理显存内存（防止连续跑死机）

每镜结束后调用一次：
```
POST http://<comfyui>/free  {"unload_models": true, "free_memory": true}
```
脚本里再 `gc.collect()`，等显存回落后再提交下一镜。

### 3.3 镜号与输出命名

- 第 1–3 集输出前缀 `MORYU_AICG_`，第 4–6 集 `MORYU2_`。
- 镜号正则要能匹配补镜字母后缀：`S\d+-\d+[a-z]?`（曾漏掉 `S4-6b`）。
- 第 1–3 集 43 镜，第 4–6 集 43 镜，共 86 镜。

---

## 4. 阶段三：拼接成 6 集

1. `make_episode_intro.py` —— 生成 6 张片头卡（片名 + 集标题），每张 3 秒。
2. `assemble_episodes.py` —— 片头 3s + 该集镜头按顺序 concat，`-c copy` 无损拼接。
3. 输出：`完整成片/第N集《title》.mp4`，此时 1024×768、未超分、无字幕。

**6 集标题**：①包在我身上 ②小满的减肥计划 ③团子的面试 ④老杜的神秘毛线 ⑤阳台上的UFO ⑥团子的生日。

---

## 5. 阶段四：×2 超分

脚本：`batch_upscale_v2.py`（批量）、`fix_upscale_56.py`（单集强制重做）。
调用 `E:\ComfyUI-H3\h3_upscale.py`，模型 `realesr-animevideov3`，×2，1024×768 → **2048×1536**，音频 `-c:a copy` 不动。输出 `完整成片_超分/`。

**提醒**：脚本会跳过"目标文件已存在"的集。若某集成品是坏片（如第 5 集曾 17MB、moov 丢失），必须用 `fix_upscale_56.py` 强制重做，否则会被误判为已完成。做完后逐集核验：时长、分辨率、`ffmpeg -v error -i ... -f null -` 解码无报错、体积量级正常（约 160–190MB）。

---

## 6. 阶段五：字幕烧录

1. `gen_subtitles.py` —— 从剧本文档的 `<d>[Chinese]…</d>` 提取逐句台词，用 ffprobe 实测每个镜头真实时长，从片头 3s 起累加排时间轴，生成 `字幕/第N集《title》.ass` 和 `.srt`。
2. `burn_subtitles.py` —— 逐句用 ffmpeg `drawtext` 把字幕烧进画面（**libass 在这台机器上加载正常但不渲染，所以必须用 drawtext**）。输出 `完整成片_超分_字幕/`。

drawtext 关键参数：
```
fontfile='C\:/Windows/Fonts/msyh.ttc':text='...':fontsize=64:fontcolor=white:
x=(w-text_w)/2:y=h-150:box=1:boxcolor=black@0.5
```

**提醒**：字幕从剧本台词生成，改了台词就要重跑 `gen_subtitles.py`。`.srt` 是纯台词文本，已单独归档到桌面作品集 `03_成品成片/台词字幕/`。

---

## 7. 阶段六：原生人声精修（B 版）

脚本：`batch_polish_final.py`。从 `完整成片_超分_字幕/` 读 6 集 → 抽原生音轨 → pedalboard 精修 → `-c:v copy` 无损装回 → `完整成片_最终/`。

**原则（用户最终定的）**：只在原生原声上精修。**不换声、不重配、不改对白、不改时序、不加 BGM、不归一化**。画面/超分/字幕/口型全不动。

### B 版精修链（6 段，顺序固定）

| 段 | 效果器 | 参数 | 作用 |
|---|---|---|---|
| 1 | Compressor | threshold −18, ratio 2.0, attack 15ms, release 150ms | 温和压峰、声音靠前 |
| 2 | LowShelfFilter | 180Hz, +1.5dB, q 0.7 | 补中低频厚度 |
| 3 | PeakFilter | 2500Hz, +1.2dB, q 1.0 | 吐字清晰度 |
| 4 | HighShelfFilter | 8000Hz, +2.0dB, q 0.7 | 空气感/通透（好听主力） |
| 5 | PeakFilter | 7000Hz, −1.5dB, q 2.0 | 齿音轻压 |
| 6 | Limiter | threshold −0.5dB, release 50ms | 挡削波尖峰 |

按 30 秒分块处理（`chunk_seconds=30`），16bit PCM 写出。装回命令：
```
ffmpeg -i 源.mp4 -i 精修.wav -map 0:v:0 -map 1:a:0 -c:v copy -c:a aac -b:a 192k -shortest -movflags +faststart 输出.mp4
```

**验收标准**：逐集打印原始 vs 精修电平，差在 ±0.4dB 内、峰值守住 0.0dB、无削波。6 集电平基准 mean ≈ −16.5dB。

**提醒**：用户试听过 B 版和 v2（修齿音版），**最终选 B（上面这套，非 v2）**。v2 把齿音 4–8k 从 +1.52dB 压到 +0.59dB、空气感保留，脚本 `polish_pedalboard_v2.py` 留在工作区备用。若后面的剧齿音明显，可考虑切 v2，但要先问用户。

---

## 8. 阶段七：归档与发布

1. `抖音发布_合集/` —— 6 集按 `01_`~`06_` 编号复制，附 `发布说明.txt`（合集名、简介两版、逐集标题、话题标签、发布顺序）。
2. 桌面作品集 —— 见 `00_制作流程SOP`（本文档）、`01_Word文档`、`02_MD源文件`、`03_成品成片`（含台词字幕）、`定妆照`。
3. 发布：抖音需本人登录上传、建合集，AI 无法代登录（没有可用授权通道）。上传顺序按 01→06。

**发布候选位默认空**：没明确指定哪一版要发之前，没有任何一条能直接发。文件名里的"终版/交付版"不作数。

---

## 9. 声音方案踩坑记录（别重复走）

| 方案 | 结果 | 结论 |
|---|---|---|
| Edge TTS / Qwen 预设 | 声线太成熟 | 否 |
| ChatTTS 抽卡/变调升调 | "很奇怪、完全不行" | 否 |
| Qwen3-TTS VoiceDesign 童声（318 那个） | 好听，但完整重配后**口型、对白情绪对不上** | 否（只余试听价值） |
| Audacity + Voxshine VST | 旧官网关站、新版要账号激活、是插件需 GUI 手调，无法批处理 | 走不通 |
| Resemble Enhance | 依赖本地编译，与本机 torch 冲突，装不上 | 放弃 |
| ffmpeg 等效 EQ 精修 | 用户听着不行 | 否 |
| **pedalboard（B 版）** | **原生音轨精修，电平持平，用户认可** | **采用** |

**总原则**：用户要的是"在原生视频原声上精修"，不是换一层新声音。任何"整条重配"的方案都会口型/情绪对不上，不要再做。

---

## 10. 已知问题与下次注意

- **第 5 集**曾出坏片（17MB、moov 丢失），已用 `fix_upscale_56.py` 重做（177MB）。重做类操作先确认目标体积量级。
- **字幕烧录**必须 drawtext，libass 不渲染。
- **连续出片**必须每镜清显存内存，否则会死机。
- **404 寓意**：文档当初没专门写。明写的只有"404 = 固定空间/家的锚点"。"404 = 找不到的页面里住着最认真生活的小家伙"是这次赋予的说法（发布说明里标为版本 A），未经用户明确认可前不要当既定设定。
- **旁证判定**：早期成片字幕曾烧着旧剧本台词，mp4 里的字幕读不出来，只能靠同名 .srt 作旁证，不要断言。

---

## 附：脚本清单（工作区 `E:\wokrcunchu\2026-11-19-10-10-33`）

出片：`_moryu_batch.py`、`_moryu_aicg.py`（在 `E:\ComfyUI-H3`）
拼接：`make_episode_intro.py`、`assemble_episodes.py`
超分：`batch_upscale_v2.py`、`fix_upscale_56.py`（调用 `E:\ComfyUI-H3\h3_upscale.py`）
字幕：`gen_subtitles.py`、`burn_subtitles.py`
精修：`polish_pedalboard.py`（B版）、`polish_pedalboard_v2.py`（修齿音备用）、`batch_polish_final.py`（批量装回）
分析：`compare_spectrum.py`（分频段能量对比）
声音试验（已否，留档）：`chattts_try.py`、`chattts_f0.py`、`qwen_voicedesign_try.py`、`qwen_voice_lock_verify.py`、`dub_ep1_gen.py`、`dub_ep1_mix.py`

> 本 `00_制作流程SOP` 文件夹内附了一份脚本副本（`脚本/`），原始路径仍以上表为准；脚本运行时依赖对应的 Python 环境和工作区相对路径，直接双击可能无法运行，需按上文路径在正确环境下调用。
