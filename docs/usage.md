# Commands and troubleshooting

[Home](../README.md) · [中文说明](#中文说明) · [Install](getting-started.md) · [Providers](providers.md)

The skill translates requests into the selected backend's commands. Verify the actual CLI with `python -m paperbanana.cli --help` and `<command> --help`; an upstream/PyPI installation may differ from the maintained fork. The [skill reference](../plugins/paperbanana/skills/paperbanana/SKILL.md) contains the wider command surface.

| Task | Skill request / command |
| --- | --- |
| Methodology figure | Ask paperbanana to draw your method from its description |
| Plot from real data | Ask paperbanana to plot your CSV/JSON and preserve the supplied values |
| One image slide | `slide` in a backend that exposes that command |
| Multiple image slides | `slide-batch`; use `--concurrent` only if the chosen backend exposes it |
| Refine an existing run | `--continue` and `--feedback` where supported |
| Polish a standalone figure image | `polish` (needs an image provider that accepts input images) |
| Start from a sketch or prior figure | `generate --image` where supported |
| Compare with a reference | `evaluate` |
| Configure access | `setup` |
| Inspect environment | `doctor` |

## Local PowerPoint renderer

From `plugins/paperbanana-slide-deck`, after `bun install --frozen-lockfile`:

```bash
bun scripts/build-deck.ts --mode editable ../../examples/editable-demo \
  --output ../../examples/editable-demo/editable-demo.pptx
```

For image mode, use `--mode image` with a directory containing the expected numbered slide images. For editable mode, a validated `slide-spec.json` is required. Image slides remain pictures; native text/table/chart/shape/line elements remain individually editable. [Full object contract](../plugins/paperbanana-slide-deck/references/editable-slide-spec.md).

To build a deck together with reviewable previews, install LibreOffice (`soffice`) and Poppler (`pdftoppm`), then run from the same bundle directory:

```bash
python scripts/editable/render-previews.py \
  --spec ../../examples/editable-demo/research-brief/slide-spec.json \
  --output-dir /path/to/your-work/research-brief-rendered
```

Use a dedicated output directory. The helper writes `deck.pptx`, `deck.pdf`, numbered PNGs and a render manifest. Keep optional Critic reports outside that directory. The reviewer verifies the current inputs and previews before calling a configured VLM; old, missing or mismatched inputs produce `unreviewed` with a nonzero exit. Local building and rendering do not require model access. See the [review commands and states](../plugins/paperbanana-slide-deck/references/editable-slide-spec.md).

## When something fails

| Symptom | Next step |
| --- | --- |
| Missing credentials | Check the selected provider's existing environment or use its setup flow; redact credentials from reports |
| Unknown image provider | Use the `_imagen` factory name, such as `google_imagen` or `openai_imagen` |
| Missing CLI command/flag | Inspect that checkout's help; check whether the feature needs the maintained fork or a preview branch |
| Skill cannot find scripts/styles | Install the complete skill/plugin bundle, not just one Markdown file |
| Critic failed or output is `UNREVIEWED` | Keep the image, report the failed review and inspect it manually. A critique with no score and no suggestions is also unreviewed, even if an older backend printed "publication-ready" |
| Request timed out | Preserve the request/output record and check whether the service completed it before resubmitting |
| A generation step waits many minutes | Usually a stalled network/proxy connection, not the model: 4K `gemini-3-pro-image` calls had a median of 60 s over 72 of the maintainer's runs. The maintained fork abandons a Google request after 300 s and retries it with a fresh connection; older checkouts can wait indefinitely. Check the network route before resubmitting |
| Editable build rejects the spec | Fix the reported missing field, bounds, source note or asset hash; do not silently switch to image mode |

Retry/fallback behavior belongs to the installed backend and route. Do not stack shell retries or switch provider merely to make a failed command appear successful. [Image 2.5 preview recovery](https://github.com/PlutoLei/paperbanana-skill/blob/codex/image25-adapter/references/image-routing.md#failure-recovery-and-response) has a separate contract.

## 中文说明

先核对当前后端的 `--help`，再使用命令或参数。`slide`、`slide-batch` 和并发能力取决于安装版本；技能文档不能替代实际 CLI 的支持情况。

图像提供商使用带 `_imagen` 后缀的名称。找不到脚本或风格文件时，检查是否只复制了 `SKILL.md`。Critic 失败时保留产出并说明“未评审”，不要据此声称通过；没有分数也没有建议的评审同样算未评审，即使旧版后端显示 “publication-ready”。超时则先查原请求状态，避免重复提交。

改已有图片用 `polish`（生图模型须支持输入图片）；从草图或旧图出发生成新图用 `generate --image`。单步生成等待很多分钟时，多半是网络或代理连接卡住，而不是模型慢：维护者本机 72 次 4K `gemini-3-pro-image` 出图的中位耗时为 60 秒。维护版后端对卡住的 Google 请求 300 秒后放弃并换新连接重试，旧版可能一直等待。

原生 PPTX 构建可运行上方命令。`editable` 模式要求完整源规范，校验失败后应修正源文件；`image` 模式生成的整页图片不会因此变成可编辑文本或图表。
