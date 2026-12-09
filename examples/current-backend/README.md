# Current-backend example: contrastive image-text pretraining

[Home](../../README.md) · [Gallery](../../docs/gallery.md) · [中文说明](#中文说明)

![Contrastive image-text pretraining figure](contrastive_pretraining.webp)

A methodology figure generated on 2026-12-09 through the full PaperBanana pipeline (retrieval, planning, styling, generation, Critic review) of the [maintained backend](https://github.com/PlutoLei/paperbanana) at commit `7228048`, with default settings. It shows a generic, well-known method, not a research result. The class probabilities are illustrative values.

## Inputs and commands

- Method text: [`contrastive_pretraining_method.md`](contrastive_pretraining_method.md)
- Caption: "Contrastive image-text pretraining: two encoders, a shared embedding space and a symmetric loss over the similarity matrix"
- Image model `gemini-nano-banana-3` (backend default), planning/review VLM `gemini-3.1-flash-lite`, both through Vertex AI (`global`). Run `run_20261209_144222_38c20e`.

```bash
python -m paperbanana.cli generate --input contrastive_pretraining_method.md \
  --caption "<caption above>" --iterations 2
# then three revisions of the same run:
python -m paperbanana.cli generate --continue-run run_20261209_144222_38c20e --iterations 1 --feedback "<feedback>"
```

## Review record

| Round | Critic score | Human check |
| --- | --- | --- |
| 1 | 9.0 | Zero-shot branch omitted the image-embedding comparison: a scientific error the Critic scored highly |
| 2 | 7.5 | Feedback applied in part; the test-image embedding was not connected to the similarity step |
| 3 | 9.0 | Zero-shot branch correct; a "Positive pairs" callout pointed at off-diagonal (negative) cells |
| 4 | 8.5 | No factual error found. Cosmetic: mixed `+`/`✓` markers on the diagonal; positive/negative pairs are not labeled in text |

The published image is round 4. The Critic's remaining suggestions (labeling positive and negative pairs) were not applied. Rounds 1 and 3 show why a Critic score is an automated opinion, not scientific acceptance: both scored 9.0 and both contained an error found by inspection.

## Files

- `contrastive_pretraining.webp`: 2720×1530, re-encoded from the pipeline's PNG with `cwebp -q 92` to stay under the repository's 1 MB example limit. Original PNG SHA-256 `3cd2b20e35632302e36f65164aba1462b17fd77eb2e5abbcbd81d0ed2f71cc5d`.
- `../previews/contrastive_pretraining.webp`: 1200 px preview (`sips -Z 1200`, `cwebp -q 86`), recorded in the [preview manifest](../previews/manifest.json).

Per-call cost was not recorded: the backend's price table has no official Nano Banana 3 price yet.

## 中文说明

这是 2026-12-09 用[维护版后端](https://github.com/PlutoLei/paperbanana)（提交 `7228048`，默认配置）走完整流水线生成的方法图：检索、规划、风格化、生图、Critic 评审。题材是公开的通用方法，不代表研究结果；分类概率为示意值。

输入文本见 [`contrastive_pretraining_method.md`](contrastive_pretraining_method.md)。生图模型为后端默认的 `gemini-nano-banana-3`，规划与评审使用 `gemini-3.1-flash-lite`，均经 Vertex AI（`global`）。首轮 `generate --iterations 2` 后，对同一运行做了三次 `--continue-run --feedback` 修改。

| 轮次 | Critic 分数 | 人工检查 |
| --- | --- | --- |
| 1 | 9.0 | 零样本分支缺少图像嵌入与文本嵌入的比较，属于科学错误，Critic 仍给高分 |
| 2 | 7.5 | 只改了一半：测试图像的嵌入没有接到相似度计算 |
| 3 | 9.0 | 零样本分支已正确；但一处“Positive pairs”标注指向对角线以外的负样本格 |
| 4 | 8.5 | 未发现事实错误。外观问题：对角线上 `+` 与 `✓` 混用，正负样本没有文字标注 |

发布的是第 4 轮。Critic 剩余的建议（标注正负样本）没有采纳。第 1、3 轮都得了 9.0 分，却都有人工检查才发现的错误，这正是 Critic 分数只代表自动评审意见、不等于科学审查的原因。

全尺寸文件为 2720×1530 的 WebP，由流水线输出的 PNG 以 `cwebp -q 92` 转码，以满足仓库示例图 1 MB 的限制；原 PNG 的 SHA-256 见上文。单次费用未记录：后端价格表尚无 Nano Banana 3 的官方价格。
