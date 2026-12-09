# Installation and first output

[Home](../README.md) · [中文说明](#中文说明) · [Providers](providers.md) · [Local PPTX demo](../examples/editable-demo/README.md)

## Choose your output

| Output | Skill | Runtime dependencies |
| --- | --- | --- |
| Scientific figure | `paperbanana` | Python backend and configured image/review providers |
| Image slide deck | `paperbanana-slide-deck` | Python backend for generation; Bun for PPTX assembly |
| Editable PPTX | `paperbanana-slide-deck` | Bun for native objects; no image API call for the included examples |

Use the [three-slide research brief](../examples/editable-demo/research-brief/README.md) to try editable output immediately, or the [one-slide object demo](../examples/editable-demo/README.md) for a minimal example. Both provide source specs and downloadable PPTX files.

## Install for your runtime

### Codex

Install each skill from its complete, self-contained directory. Choose the figure skill, the deck skill, or both.

```bash
# Scientific figures
npx skills add https://github.com/PlutoLei/paperbanana-skill/tree/master/plugins/paperbanana/skills/paperbanana -a codex

# Image decks and editable PPTX
npx skills add https://github.com/PlutoLei/paperbanana-skill/tree/master/plugins/paperbanana-slide-deck -a codex
```

Use these specific paths to select the intended bundle. A repository-root discovery command can stop at the root skill and omit the deck skill. The deck bundle must retain its `scripts`, `references`, `package.json` and lockfile.

### Claude Code

Add the marketplace and choose the plugins you need:

```bash
claude plugin marketplace add PlutoLei/paperbanana-skill
claude plugin install paperbanana@paperbanana-skills
claude plugin install paperbanana-slide-deck@paperbanana-skills --scope project
```

Reload skills in your runtime after installation. Installing a skill does not configure API access, install Bun or install its Python backend. Check which skills the installer selected; runtime discovery and plugin installation are different mechanisms.

## Python backend

Use the maintained fork for the pipeline and image-slide features described here. Run this in a directory where you want a new checkout; existing users can keep their configured environment.

```bash
git clone https://github.com/PlutoLei/paperbanana.git
cd paperbanana
python -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[google]'
python -m paperbanana.cli --help
python -m paperbanana.cli setup
```

On Windows, activate `.venv\Scripts\Activate.ps1` in PowerShell instead. Configure credentials through your own environment/setup process; never include them in prompts or issues. Gemini users can keep their existing Google configuration. The maintained fork can also use Vertex AI with Application Default Credentials instead of an API key; see [Vertex setup](providers.md#keep-existing-gemini-and-vertex-workflows). Installing this skill does not add Vertex support to an older backend checkout.

For OpenAI image generation, install the backend's OpenAI extra with `python -m pip install -e '.[openai]'`, configure your OpenAI access, and retain a suitable VLM provider for pipeline planning/review. See [provider roles](providers.md). Check the chosen checkout's `--help`; features can differ between the maintained fork, upstream and PyPI versions.

The standalone editable PPTX renderer uses Bun and the dependencies in this repository. It can run without the Python backend or image credentials. [Build the included example](../examples/editable-demo/README.md).

## First figure

Once the backend is configured, ask your agent to use `paperbanana` and describe the figure. For example:

> Use paperbanana with Gemini to draw a four-layer CNN with batch normalization. Label the input, convolution blocks and classifier. Use a white background and a restrained palette. Return the image and its review status.

The agent should identify the configured backend and preserve an explicit provider choice. The generated image and the Critic result are separate outputs: inspect the actual figure even when automated review succeeds. [More recipes](prompts.md).

## Manual installation

Copy the complete skill bundle, including referenced files and scripts. Downloading only a `SKILL.md` can leave the deck skill without its renderer or styles. Use fresh destination directories or reconcile an existing installation before copying; nested copies and stale files can shadow an update. For an existing repository checkout, a Codex example is:

```bash
# Run from the paperbanana-skill repository root.
SKILLS_DEST="$HOME/.codex/skills"
mkdir -p "$SKILLS_DEST"
cp -R plugins/paperbanana/skills/paperbanana "$SKILLS_DEST/paperbanana"
cp -R plugins/paperbanana-slide-deck "$SKILLS_DEST/paperbanana-slide-deck"
```

Other runtimes use their own skill directory. This example does not install a Claude plugin or migrate another runtime's settings.

## 中文说明

先选择产出，再按运行环境安装。科研图使用 `paperbanana`；图片式幻灯片和原生可编辑 PPTX 使用 `paperbanana-slide-deck`。Codex 按上方 [Codex 安装段落](#codex)分别安装完整目录，避免仓库根目录发现只装到插图技能；Claude Code 使用[插件市场命令](#claude-code)。

安装完成后刷新技能列表，并核对实际安装了哪些技能。技能安装器、Claude 插件市场与 Python 包是三个独立环节。

### Python 后端

插图和图片式幻灯片流水线使用[维护版 Python 仓库](https://github.com/PlutoLei/paperbanana)。首次使用可按本页上半部分创建虚拟环境、安装所选提供商的依赖并运行 `setup`。已有环境可继续使用，不必为了改版重新克隆或迁移配置。

使用 Gemini 时保留现有 Google 认证方式；维护版后端也可以改走 Vertex AI（ADC 认证，无需 API key），设置方法见[提供商说明](providers.md#中文说明)。技能安装本身不会给旧版后端补上 Vertex 接口。OpenAI 生图需要对应依赖和访问配置，流水线的规划、评审还需要可用的 VLM。

只构建原生可编辑 PPTX 时，可以直接运行仓库内的[三页研究汇报示例](../examples/editable-demo/research-brief/README.md#中文说明)或[单页对象示例](../examples/editable-demo/README.md#中文说明)。渲染需要 Bun，无需 Python 生图后端或图片 API 密钥。

### 第一个任务

> 用 paperbanana 和 Gemini 画一个带批量归一化的四层 CNN。标清输入、卷积模块和分类器，使用白底和克制配色，返回图片及评审状态。

手动安装时应复制完整目录，保留技能引用的脚本与风格文件。覆盖旧安装前先核对目录层级，避免把新文件嵌套进旧技能目录。[更多命令与排障](usage.md#中文说明)。
