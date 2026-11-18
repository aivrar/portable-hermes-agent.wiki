## Troubleshooting

See each section for specific troubleshooting guides.

## Updating

- Portable Hermes has two independent update channels: the portable wrapper and the Hermes core. See [[Keeping Portable Hermes Updated]] for the full workflow.
- For normal maintenance, close Hermes and gateways, then run `UPDATE.bat` (or `hermes.bat update`). It updates the wrapper first, then asks whether to update the Hermes core.
- To check the core without installing, ask: "Check whether upstream Hermes Agent has updates. Do not install anything yet."
- To install a newer Hermes core from inside Hermes, ask it to run `update_hermes`, then restart Hermes after success.
- Neither updater touches `.env`, `cli-config.yaml`, your Hermes home (settings, sessions, custom tools), `extensions\`, `workflows\` or `workspace\`. If you edited a file that an update replaces, your copy is kept under `.portable\kept\`.
- If step 1 of `UPDATE.bat` says "git checkout: update the wrapper with git pull", you are running from a Git clone. Update Portable Hermes itself with `git pull`; the Hermes core step of `UPDATE.bat` works as usual.
- If an updater says "could not reach GitHub", check your internet connection or proxy. Nothing was changed.
- If an updater reports locked files, close all Hermes windows and gateways, check Task Manager for remaining Hermes or Python processes, and retry.

### "This folder is GitHub's source download of Portable Hermes"

You downloaded "Source code (zip)" from a release page, or used the green "Code > Download ZIP" button. Those automatic downloads do not contain the portable tools, so they cannot be installed. Nothing was installed or changed. Open the [latest release](https://github.com/aivrar/portable-hermes-agent/releases/latest), download `portable-hermes-agent-vX.Y.Z.zip` from the Assets list, extract it into a new folder and run `START.bat` there.

### "NOTE: the update is not finished. Run UPDATE.bat once more."

This appears when you start Hermes in a folder that came from v1.4.18 or older after the first of its two update runs. Hermes still works. Close it and run `UPDATE.bat` again to finish the update. If the message is followed by "Hermes was not started: its core is incomplete until UPDATE.bat has run once more", do the same; your settings and data are kept.

### UPDATE.bat says to run it once more

If you see this message, this is expected when updating an install made with v1.4.18 or older:

> Portable Hermes: the previous updater has installed the new launchers. Run UPDATE.bat once more. It finishes the update: the portable Python is upgraded if the newest Hermes core needs it, then the core.

The old updater installed the new launchers and stopped. Double-click `UPDATE.bat` again. The second run finishes the update, and it asks before it upgrades the portable Python. See "Coming from v1.4.18 or Older" in [[Keeping Portable Hermes Updated]].

### A download fails during setup or an update

From v1.5.1, setup and the updaters try a failed download again by themselves (up to 4 attempts, a few seconds apart). You may see lines like:

> download failed (...); trying again (2 of 4) ...

That is normal on a shaky connection; let it continue. A partly downloaded file is never used.

If it ends with "gave up after 4 attempts" and an error such as "Failed to download Python. Check your internet connection." or "Could not download Tkinter.", nothing is broken: check your internet connection, proxy or firewall, then run `START.bat` (or `UPDATE.bat`) again. It continues from where it stopped. In v1.5.0 and older a single dropped connection ends setup with the same error; running it again is the fix there too.

### Text is too large or buttons have no labels

This happened in v1.6.0 and older when Windows display scaling was above 100% (Settings > System > Display > Scale). It is fixed in v1.6.1: close Hermes and run `UPDATE.bat`.

### A model loaded in the LM Studio panel is called "hermes-" and a number

Versions before v1.6.1 gave a model loaded from the panel that kind of name. Update to v1.6.1 or newer, then load the model again from the panel: it keeps its real name.

### "context window of 32,768 tokens, which is below the minimum 64,000"

Hermes needs a model loaded with at least 64,000 tokens of context. Up to v1.6.1 the sidebar loaded local models with 32,768, so a model picked there could not chat. Update to v1.6.2 or newer (`UPDATE.bat`), then pick the model again. On an older version, load the model from **Tools > LM Studio** instead; that panel uses 65,536.

If you loaded the model in LM Studio itself, reload it there with a context length of 64,000 or more.

### The first message of a chat takes a minute or more

That is normal with a local model: before it can answer, the model reads Hermes's instructions and the list of tools (tens of thousands of tokens). The reply shows `Waiting for the model...` with a running clock while this happens. Later messages in the same chat are much faster. If every message is slow, the model probably does not fit on your graphics card: see the note next to the GPU box in the LM Studio panel and try **All GPUs (largest first)** or a smaller context window.

### "This model may not fit on this card with this context"

An estimate shown next to the GPU box (v1.6.5 and newer). Loading is still allowed, but a model that barely fits or spills over can take several minutes to load and answers slowly. Choose **All GPUs (largest first)**, a smaller context window (not below 64,000), or a smaller model.

### "... did not pass Portable Hermes's checks ... Please report it"

Shown after an install or a core update (v1.6.4 and newer). Before a new Hermes core is accepted, Portable Hermes tests it, including creating, reopening and deleting a chat in a throwaway folder. A core that fails is not installed: an update keeps the core you had, and a first install uses the last core this project has verified. Your install keeps working. Please report it at [Issues](https://github.com/aivrar/portable-hermes-agent/issues) with the lines the updater printed, so the wrapper can be fixed for the new core.

### "A reply is still running. Press Stop first, then try again."

Hermes does not change the model, the settings or the chat while it is writing a reply. Press **Stop** (or wait for the reply to finish) and try again.

### The console shows a warning about SQLite and a "WAL-reset" bug

When you start Hermes from `hermes.bat`, the Hermes core may print a line that says the linked SQLite "is vulnerable to the WAL-reset corruption bug" and suggests `hermes update`. The SQLite library is part of the portable Python, which Portable Hermes takes unchanged from python.org, so `hermes update` (or `UPDATE.bat`) does not change it. The core already works around the problem for new databases by not using the affected mode, and Hermes works normally. The warning will go away when a Python release with a newer SQLite is adopted. Keeping a backup of your Hermes home (normally `%USERPROFILE%\.hermes`) is good practice in any case.

### Hermes says an update or Python upgrade was interrupted

If a window was closed or the PC lost power during an update, Hermes settles it the next time you start, before Hermes itself runs. What you may see:

- "Finishing an update that was interrupted..." or "An upgrade of the portable Python was interrupted. Settling it first." Let it finish. The update is finished or undone, and a Python upgrade does not ask its question again.
- "NOTE: an earlier update was interrupted while it was changing Python packages. Some features may not work until you run UPDATE.bat, which finishes the change." Close Hermes and run `UPDATE.bat`.
- "Hermes was not started because the interrupted update could not be settled. See the message above." Read the message above it, follow what it says, and start Hermes again.
- "an update was interrupted, and the file needed to undo it (.portable\recover.py) is missing. Hermes was not started. Run install.bat to repair this folder." Run `install.bat`. Your settings and data are kept.
- "The incomplete python_embedded could not be moved: a program is still using it. Close every Hermes window and start Hermes again." Do that, then start Hermes again.

## Getting Help

- **Ask Hermes!** Type your question in the chat — Hermes can search this guide for answers using the `search_guide` tool
- **File > API Key Setup** — Check which services are connected
- **Tools > Permissions** — Adjust what Hermes can do if something is blocked
- **Tools > Extensions** — Check if extension servers are running
- **Tools > LM Studio** — Manage local AI models
- Visit the GitHub repository for bug reports and feature requests
