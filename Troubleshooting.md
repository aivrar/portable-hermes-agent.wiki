## Troubleshooting

See each section for specific troubleshooting guides.

## Updating

- Portable Hermes has two independent update channels: the portable wrapper and the Hermes core. See [[Keeping Portable Hermes Updated]] for the full workflow.
- For normal maintenance, close Hermes and gateways, then run `UPDATE.bat` (or `hermes.bat update`). It updates the wrapper first, then asks whether to update the Hermes core.
- To check the core without installing, ask: "Check whether upstream Hermes Agent has updates. Do not install anything yet."
- To install a newer Hermes core from inside Hermes, ask it to run `update_hermes`, then restart Hermes after success.
- Neither updater touches `.env`, `cli-config.yaml`, your Hermes home (settings, sessions, custom tools), `extensions\`, `workflows\` or `workspace\`. If you edited a file that an update replaces, your copy is kept under `.portable\kept\`.
- If an updater says "this install is a git checkout", you are running from a developer Git clone. The portable updaters do not rewrite Git clones; update with `git pull`.
- If an updater says "could not reach GitHub", check your internet connection or proxy. Nothing was changed.
- If an updater reports locked files, close all Hermes windows and gateways, check Task Manager for remaining Hermes or Python processes, and retry.

### UPDATE.bat says to run it once more

If you see this message, this is expected when updating an install made with v1.4.18 or older:

> Portable Hermes: the previous updater has installed the new launchers. Run UPDATE.bat once more. It finishes the update: the portable Python is upgraded if the newest Hermes core needs it, then the core.

The old updater installed the new launchers and stopped. Double-click `UPDATE.bat` again. The second run finishes the update, and it asks before it upgrades the portable Python. See "Coming from v1.4.18 or Older" in [[Keeping Portable Hermes Updated]].

### A download fails during setup or an update

From v1.5.1, setup and the updaters try a failed download again by themselves (up to 4 attempts, a few seconds apart). You may see lines like:

> download failed (...); trying again (2 of 4) ...

That is normal on a shaky connection; let it continue. A partly downloaded file is never used.

If it ends with "gave up after 4 attempts" and an error such as "Failed to download Python. Check your internet connection." or "Could not download Tkinter.", nothing is broken: check your internet connection, proxy or firewall, then run `START.bat` (or `UPDATE.bat`) again. It continues from where it stopped. In v1.5.0 and older a single dropped connection ends setup with the same error; running it again is the fix there too.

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
