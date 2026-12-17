# 真寻（緒山まひろ）GPT-SoVITS v2Pro 语音模型

《别当欧尼酱了！》角色 **緒山まひろ（真寻）** 的 GPT-SoVITS v2Pro 自训语音模型 + 参考音 + 试听。

> 非官方、粉丝向；音色与台词版权归动画方 / 声优所有，仅供学习交流，请勿商用或二次分发原音频。

## 模型一览

| 模型 | 训练数据 | 相似度 vs 1.wav | 相似度 vs 2.wav | 说明 |
|---|---|---|---|---|
| **zx_mix**（推荐）| 120 段 / 508.2 s | **0.7708** | **0.6988** | 合并 旧自训 + 情绪切段 |
| zx_seg | 72 段 / 296.9 s | 0.7646 | 0.6971 | 46 段按情绪时间点切分 |
| zx_own | 46 段 / 309.4 s | 0.758* | — | 原始 46 段切片 |
| zx（原作者版）| 46 段 | 0.7277 | — | 作者 v2Pro 模型（对照）|
| ren2（v5turbo 零样本）| — | 0.6748 | 0.6309 | 旧版，作对照 |

\* 单句对照：0.7824（同一句 seed 随机）。

相似度为 ERes2NetV2 声纹余弦；两个参考音都来自同一角色（同一人）。
自训模型在第三方参考 2.wav 上的相似度高于作者版和旧版。

## 下载（Release 资产）

在 **Releases** 里下载权重（每份约 130–150 MB）：

| 文件 | 说明 |
|---|---|
| `zx_mix-e15.ckpt` + `zx_mix_e15_s915.pth` | GPT + SoVITS，**推荐** |
| `zx_seg-e15.ckpt` + `zx_seg_e15_s1080.pth` | GPT + SoVITS |
| `zx_own-e15.ckpt` + `zx_own_e15_s690.pth` | GPT + SoVITS |

## 使用（GPT-SoVITS v2Pro）

1. 准备 GPT-SoVITS（v2Pro 版本，支持 `s2v2Pro.json`）。
2. 把权重放进：
   - `GPT_weights_v2Pro/<name>-e15.ckpt`
   - `SoVITS_weights_v2Pro/<name>_e15_s*.pth`
3. 复制 `configs/tts_infer_zx_mix.yaml` 到 `GPT_SoVITS/configs/`（按实际文件名改路径），
   在推理入口（WebUI / `TTS_Config`）选用它。
4. 参考音：`reference/ref_1_calm.wav`，对应文本：
   `これは便利だな上司は装備が充実してるよな`
   （`reference/ref_2.wav` → `なんか知らんが助かった 病弱設定の生きたなぁ`）
5. 输出采样率 32000 Hz。v2Pro 的输出在静音段有少量高频底噪，
   可加 ffmpeg 门限：`agate=threshold=0.02:ratio=4:attack=5:release=80`（SNR 35→47 dB）。

## 零样本（v5turbo，旧版）

不训练，直接用官方 GPT-SoVITS v5turbo 预训练底模做 zero-shot（旧版「真寻」就是这个）：

- 配置：`configs/tts_infer_v5turbo.yaml`（`version: v5turbo`；权重用 GPT-SoVITS 自带的
  `pretrained_models/s1v3.ckpt` + `gsv-v5-pretrained/s2Gv5turbo.pth`，**不需要 Release 权重**）
- 参考音：`reference/zeroshot_ren2.wav`
- 参考文本：`モミジのことはあだ名で呼ばないの?スキルの組み合わせが大事だな`
- 输出 48 kHz；静音段底噪比 v2Pro 低（SNR 40.3 dB），不用门限
- 试听：`samples/05_zeroshot_v5turbo.mp3`

### 情绪参考音（`reference/styles/`）

| 文件 | 8 维映射 | 参考文本 |
|---|---|---|
| `平静.wav` | calm | これは便利だな上司は装備が充実してるよな |
| `开心.wav` | happy | もう飯だ飯豪華に行くぞ |
| `疑问.wav` | calm | 顔を洗うときどうしても濡れんだようん |
| `惊讶.wav` | surprised | モミジもこれからだって姉妹なんだしさ |
| `悲伤.wav` | sad | こんなことなら早くあのゲームクリアしとけばよかった |
| `害羞.wav` | — | 何がお姉ちゃんだみはりはお前の妹だろ |
| `害怕.wav` | afraid | 自分の部屋で突然女の子と二人きり |
| `愤怒.wav` | angry | 俺は男らしさを取り戻すいや |
| `委屈.wav` | sad | そうか?そういや見張りも決して小さくないし |
| `忧郁.wav` | melancholic | ような なんだ見張りのやつ今更トイレくらいであんな慌てて |
| `紧张.wav` | afraid | いや早々に休んだらみんなに心配されるだろ |

（情绪标签由作者手动听音标注，同一段里可能有时序上的情绪切换；上表取主情绪。）

## 试听

`samples/` 里是 zx_mix 用不同参考音生成的 4 条 mp3（seed 42、已 loudnorm）：
`01_平静参考`、`02_开心参考`、`03_疑问参考`、`04_开心参考_质问句`；
`05_zeroshot_v5turbo` 是零样本旧版（同句）的对照。

## 训练记录

- 数据：`别当欧尼酱了！` 动画提取的人声切片（ren2 32 + renxz 16 + 情绪切段 72 = 120 条）。
- 预处理：1a 文本+BERT → 1b HuBERT → 1b2 说话人特征(Eres2NetV2) → 1c semantic → s2 15 ep / batch 2 → s1 15 ep / batch 4。
- 环境：Windows，RTX 5070 Ti Laptop 12 GB，torch cu128。
- 权重文件：GPT（s1）`<name>-e15.ckpt`，SoVITS（s2）`<name>_e15_s*.pth`（新版权重：前两字节是版本标签 `05` = v2Pro，勿改成 `PK`）。

## 许可 / 注意

- 本项目仅为个人学习用途，不提供任何音源版权；模型音色归原作方所有。
- 上述相似度指标只是自动声纹评测，不等同于人耳听感；实际效果以试听为准。
