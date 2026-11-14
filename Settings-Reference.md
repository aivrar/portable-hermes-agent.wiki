# Settings Reference

Portable Hermes keeps user-editable settings in the extracted app folder and in the Hermes profile directory. Secrets belong in `.env`; behavior settings should use the GUI or `config.yaml` when available.

## Release and Update Paths

- Latest release: https://github.com/aivrar/portable-hermes-agent/releases/latest
- Update Portable Hermes: `UPDATE.bat` (or `hermes.bat update`). It updates the portable wrapper first, then asks whether to update the Hermes core.
- Update options: `UPDATE.bat --core` (wrapper, then core, without asking), `UPDATE.bat --no-core` (wrapper only), `UPDATE.bat --yes` (never asks; wrapper only unless `--core` is given)
- Optional Hermes core check/update from the chat: ask Hermes to check first, then run `update_hermes` if wanted

`UPDATE.bat` step 1 updates the portable wrapper (launchers, desktop GUI, portable tools and skills, installer and updater) from `aivrar/portable-hermes-agent` releases.

`UPDATE.bat` step 2, `UPDATE.bat --core` and `update_hermes` update the Hermes core (the agent itself) from `NousResearch/hermes-agent`. The new core is installed and tested in a staging folder before any file is replaced, and the previous core stays if anything fails.

These are independent update channels. Updating the wrapper does not move the core back to an older version. Restart Hermes after a core update. See [[Keeping Portable Hermes Updated]] for cadence, exact prompts, how to update from v1.4.18 or older, and the complete recommended sequence.

## Secrets

Store API keys and tokens in `.env`.

| Variable | Description |
|----------|-------------|
| `OPENROUTER_API_KEY` | OpenRouter API key |
| `OPENAI_API_KEY` | OpenAI-compatible API key |
| `FIRECRAWL_API_KEY` | Web search and page reading |
| `SERPER_API_KEY` | Google-quality search through Serper |
| `FAL_KEY` | Image generation through FAL.ai |
| `BROWSERBASE_API_KEY` | Cloud browser automation |
| `GITHUB_TOKEN` | Higher API rate limits for GitHub-backed features |

## Model Settings

| Setting | Description | Example |
|---------|-------------|---------|
| `LLM_MODEL` | Active model name | `google/gemini-2.5-flash` |
| `OPENAI_BASE_URL` | OpenAI-compatible endpoint | `https://openrouter.ai/api/v1` |
| `OPENAI_API_TYPE` | Provider mode when needed | `openai` |

## Extension URLs

| Variable | Default | Description |
|----------|---------|-------------|
| `TTS_SERVER_URL` | `http://localhost:8200` | TTS server address |
| `MUSIC_SERVER_URL` | `http://localhost:9150` | Music server address |
| `COMFYUI_URL` | `http://localhost:8188` | ComfyUI address |

## What Is Preserved During Updates

Neither updater changes these:

- `.env` and `cli-config.yaml`
- Your Hermes home (normally `%USERPROFILE%\.hermes`: settings, sessions, custom tools, LM Studio settings, language and other GUI preferences)
- `extensions\`, `node_modules\`, `workflows\` and `workspace\`
- Desktop apps you built in `apps\desktop\release\`

`python_embedded\` changes only when a core update installs the packages that core needs, and in the Python upgrade for installs from v1.4.18 or older, which keeps the old folder as `python_embedded.old-<version>`.

The wrapper update does replace the launchers (`START.bat`, `UPDATE.bat`, `hermes.bat`, `hermes_gui.bat`), the GUI and the portable tools. If you edited a file that an update would replace, your copy is kept first under `.portable\kept\`.
