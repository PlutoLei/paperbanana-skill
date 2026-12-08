# Backend command examples

Run these in the selected PaperBanana Python environment. Replace placeholders
with actual paths and check `<command> --help` first; upstream, the maintained
fork and installed releases can differ. None of these examples configures keys.

```bash
python -m paperbanana.cli generate --input method.txt --caption "Method overview"
python -m paperbanana.cli plot --data results.csv --intent "Compare accuracy by condition"
python -m paperbanana.cli slide --input slide-prompt.md
python -m paperbanana.cli slide-batch --prompts-dir prompts --output-dir deck
python -m paperbanana.cli evaluate --generated generated.png --reference reference.png --context method.txt --caption "Method overview"
python -m paperbanana.cli polish --input figure.png --venue neurips
python -m paperbanana.cli generate --input method.txt --caption "Method overview" --image sketch.png
python -m paperbanana.cli doctor
```

`polish`, `generate --image` and `--num-candidates` reached the maintained fork
with its 2026-12-08 sync to upstream v0.3.0; `generate --venue` now also
accepts user style packs (`paperbanana venues list`), while `polish --venue`
accepts only the built-in venues. `polish` sends the original image to
the image provider, so it needs one that accepts input images. `--num-candidates
N` runs N image branches and multiplies image cost; use it only when the
request authorizes that spend.

For an explicitly selected provider, use the supported command flags, for example
`--image-provider google_imagen`. Do not assume VLM names also work as image
factory names. Preserve an existing Vertex configuration in the user's backend.

For `generate`, a supported `--continue-run <run-id> --feedback <text>` can revise
a specific run; pass the same `--output-dir` the run was created under. Verify
the run's input, provider and output before continuing. Do not use an
unspecified latest run when several tasks are present.

Use `slide --list-styles` to discover installed backend presets. Bundled deck
style documents and backend preset names are separate resources.

Concurrency and early-stop features depend on the installed backend. Select
parallelism within its documented limits and the authorized resource scope;
do not infer timing, cost or quality guarantees from historical sample runs.
