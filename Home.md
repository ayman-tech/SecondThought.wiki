# SecondThought developer guide

Everything you need to run, change and release SecondThought from source. **Just want to use the extension?** Download the setup file from the [latest release](https://github.com/ayman-tech/SecondThought/releases/latest) and double-click it. You don't need anything on this page.

SecondThought has two parts:

- **The Chrome extension** spots heated or casual wording while you type and suggests a calmer version. It talks to a small local service (`extension/api`) that runs our fine-tuned `both-t5` model on the CPU.
- **The website** (`website/`) is the product site, the setup page for the extension, the Steering Lab and the evaluation dashboard.

## Requirements

- [Git](https://git-scm.com/) and [uv](https://docs.astral.sh/uv/getting-started/installation/) (uv brings Python 3.12)
- Chrome, Edge or Brave
- About 4 GB of free space. No GPU and no API key needed.

## Set up

```bash
git clone https://github.com/ayman-tech/SecondThought.git
cd SecondThought
uv sync --extra evaluation
uv run python scripts/get_model.py
```

`get_model.py` downloads `both-t5` (about 240 MB) from [Hugging Face](https://huggingface.co/SaiRahul5/secondthought-both-t5) into `models/both-t5/`. Already have it? Copy the folder there instead.

## Run the extension

1. Start the service and leave it running:

   ```bash
   uv run python -m extension.api.server
   ```

   Check it at http://127.0.0.1:8000/health. It should say `"status": "ok"`.

2. Open `chrome://extensions`, turn on **Developer mode**, click **Load unpacked** and pick `extension/frontend/` (the folder with `manifest.json`).

3. Type something heated in a Gmail draft, for example `This stupid invoice for $4,500 is due on March 3.`, and click the **SecondThought?** bubble.

After changing the extension's code, click ↻ on SecondThought in `chrome://extensions`. After changing the service, restart it.

## Run the website

```bash
uv run python -m website.api.server
```

Open http://127.0.0.1:8001. The first start downloads the Qwen model for the Steering Lab, which takes a while. The extension service and the website run separately, each in its own terminal.

## Checks

The website's JavaScript has small unit tests that load no models:

```bash
cd website/frontend && node --test tests/*.test.js
```

Or `make test` from the repo root on macOS and Linux.

To check the Steering Lab's vector files:

```bash
uv run python -m website.api.check_setup
```

To check the extension end to end, start the service and try the Quick test in the [extension guide](https://github.com/ayman-tech/SecondThought/blob/master/extension/README.md#quick-test-about-a-minute). Each example lists its expected output. The command line runs the same model:

```bash
uv run secondthought rewrite "This stupid invoice for $4,500 is due on March 3."
```

## Install from a terminal

The setup files on the release just run these, so they're handy for Linux or for anyone who prefers a terminal. They install into `~/SecondThought`:

```powershell
irm https://raw.githubusercontent.com/ayman-tech/SecondThought/master/scripts/install.ps1 | iex   # Windows
```

```bash
curl -fsSL https://raw.githubusercontent.com/ayman-tech/SecondThought/master/scripts/install.sh | sh   # macOS / Linux
```

Optional settings, set before running:

| Variable | What it does |
|---|---|
| `SECONDTHOUGHT_HOME` | Where to install (default `~/SecondThought`) |
| `SECONDTHOUGHT_MODEL` | Path to a `both-t5` folder or zip to copy in instead of downloading |
| `SECONDTHOUGHT_MODEL_REPO` | Another Hugging Face repo to download the model from |
| `SECONDTHOUGHT_NO_BROWSER` | Don't open the browser at the end |
| `SECONDTHOUGHT_NO_SHORTCUT` | Don't add the Desktop shortcut |

## Configuration

- `extension/api/config.toml`: the rewrite steps, the facts guard, and the tone-check models and thresholds.
- `extension/frontend/settings.js`: `SITE_URL`, the website address the extension links to.
- `SECONDTHOUGHT_WEBSITE_ORIGINS` (extension service): which website origins may call it.
- `SECONDTHOUGHT_EXTENSION_API_URL` (website): the service the Community page checks.

## Make a release

Releases contain only the two setup files, so users can't pick the wrong one.

1. Bump `"version"` in `extension/frontend/manifest.json` and merge it through a PR.
2. Tag the merged commit and push the tag:

   ```bash
   git checkout master && git pull
   git tag extension-v0.5.0
   git push origin extension-v0.5.0
   ```

The `Release extension` workflow checks that the tag matches `manifest.json` and publishes `SecondThought-Setup-Windows.cmd` and `SecondThought-Setup-macOS.zip`. GitHub always adds the "Source code" archives too; those can't be removed.

## Update the model on Hugging Face

Needs a write token from https://huggingface.co/settings/tokens:

```bash
uv run hf auth login
uv run hf upload SaiRahul5/secondthought-both-t5 models/both-t5 . --exclude training_args.bin
```

## Troubleshooting

- **`/health` says `"status": "error"`**: the detail says why, usually a missing `models/both-t5`. Run `uv run python scripts/get_model.py`.
- **Tone check says `error`**: the evaluation extras are missing. Run `uv sync --extra evaluation`.
- **The bubble doesn't appear**: refresh the page you're writing on, and check the dot in the extension's popup is green.
- **Port 8000 is already in use**: another copy of the service is running. Close it first.
- **Two SecondThought extensions in Chrome**: you loaded both your checkout and `~/SecondThought`. Remove one.
- **The first start is slow**: the service downloads the tone-check models (about 500 MB) the first time. Later starts take a few seconds.

## More detail

- [Extension guide](https://github.com/ayman-tech/SecondThought/blob/master/extension/README.md): how it works, the API, known limits
- [Website guide](https://github.com/ayman-tech/SecondThought/blob/master/website/README.md): the Steering Lab and its controls
- [Main README](https://github.com/ayman-tech/SecondThought/blob/master/README.md): research notebooks, evaluation and the repository layout