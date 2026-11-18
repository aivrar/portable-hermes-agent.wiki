# Keeping Portable Hermes Updated

Portable Hermes is made of **two parts that update separately**:

- **The portable wrapper** is everything that makes Hermes portable on Windows: the launchers (`START.bat`, `UPDATE.bat`, `hermes.bat`, `hermes_gui.bat`), the desktop GUI, the portable tools and skills, and the installer and updater.
- **The Hermes core** is the agent itself, from the upstream [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) project. It changes frequently, sometimes daily, but you decide when to adopt those changes.

The release ZIP you download contains only the wrapper. It does not contain a copy of Hermes Agent. The first start downloads the latest Hermes core, so a new install starts on the newest core. (If the newest core cannot run in the portable runtime, setup falls back to the last upstream version this release has verified.) After that, you decide when to update each part.

| Update channel | Source | What it updates | Best use |
|---|---|---|---|
| **Portable wrapper** | `aivrar/portable-hermes-agent` releases | Launchers, desktop GUI, portable tools and skills, the installer and updater | Normal maintenance; recommended for everyone |
| **Hermes core** | `NousResearch/hermes-agent` (latest `main`) | The agent itself | Optional access to the newest upstream features and fixes |

`UPDATE.bat` runs both in order: the wrapper step first, then a question about the core. The two channels are independent. Updating the wrapper does not move your core back to an older version, and you can skip the core step whenever you like.

## Recommended Update Sequence

1. Finish or save any active Hermes work.
2. Close Hermes windows and any running Hermes gateways.
3. Double-click `UPDATE.bat` in the Portable Hermes folder.
4. Step 1 updates the portable wrapper. Step 2 shows how far behind upstream your core is and asks `Update the Hermes core now? [y/N]`. Answer `y` to update the core, or press Enter to leave it as it is. If your core is already current, step 2 says so and does not ask.
5. Start Hermes again. Always restart Hermes after a core update.

## 1. Update the Portable Wrapper

Close Hermes and double-click:

```batch
UPDATE.bat
```

`hermes.bat update` does the same thing and accepts the same options.

### What this step does

- Downloads the latest release from `aivrar/portable-hermes-agent`
- Checks every file against the release's manifest
- Replaces only wrapper files (launchers, GUI, portable tools and skills, installer and updater)
- Checks the result, and rolls everything back if a step fails

It never touches the Hermes core or your own data.

### Options

| Command | What it does |
|---|---|
| `UPDATE.bat` | Wrapper update, then asks about the core |
| `UPDATE.bat --core` | Wrapper update, then core update without asking |
| `UPDATE.bat --no-core` | Wrapper update only |
| `UPDATE.bat --yes` | Never asks (wrapper only unless `--core` is given) |
| `UPDATE.bat --yes --core` | Wrapper and core without asking, including the Python upgrade described below if the core needs it |

### When to run it

- When a new Portable Hermes release is announced
- When a fix or security notice is published
- Every week or two as a simple routine, if you want to stay current

You do not need to run it every day.

## 2. Update the Hermes Core

You can update the core in three ways:

- Answer `y` to the core question at the end of `UPDATE.bat`
- Run `UPDATE.bat --core` to do the wrapper step and the core step without being asked
- Ask Hermes in the chat, which uses the agent tools `check_hermes_updates` and `update_hermes`

To check without installing anything, ask:

> Check whether upstream Hermes Agent has updates. Do not install anything yet.

`check_hermes_updates` reports how many upstream commits behind your core is, and whether a newer Portable Hermes release has been published. It changes nothing.

If you want the update, ask:

> Update upstream Hermes Agent. When finished, tell me whether I should restart.

### How a core update protects your install

- The new core is downloaded into a staging folder (`.portable`) inside the Portable Hermes folder, its packages are installed, and it is tested in a separate process **before** any file is replaced.
- Files are then replaced and tested again. If anything fails, every file goes back to how it was, and changed Python packages are put back to their previous versions and checked.
- If the update is interrupted (window closed, power lost), the next start of Hermes settles it before Hermes itself runs: it is undone, or finished if it had already been committed.
- If the Python packages cannot all be put back (for example a file is in use), the update tells you, and running `UPDATE.bat` again finishes the job.
- If you edited a file that an update would replace, the update copies your version to a dated folder under `.portable\kept\` first.

If the checks refuse a new core, the updater says so and asks you to report it at [Issues](https://github.com/aivrar/portable-hermes-agent/issues). Nothing is lost: your install keeps working on the core it had. Since v1.6.4 the checks include a full chat life cycle (create, read back, reopen, delete) in a throwaway folder.

### Restart after a core update

Restart Hermes (close and reopen the GUI or CLI) after a core update. The running Python process already loaded the old code, so a restart is what activates the new one.

## Coming from v1.4.18 or Older

Installs made with v1.4.18 or older update in two runs.

**Files in `tools\custom`:** since v1.6.0 the old updater no longer touches the `tools` folder, so files you placed in `tools\custom` by hand stay where they are. (Before v1.6.0 was published, the old updater deleted them during the first run.) A copy somewhere else before a big update is still a sensible habit. Tools you created through the tool maker are stored in your Hermes home, not in that folder, and were never affected.

1. **First run of `UPDATE.bat`.** The old updater installs the new launchers, finishes with its usual "Update complete", and then shows this message: "Portable Hermes: the previous updater has installed the new launchers. Run UPDATE.bat once more." This is expected, not an error. Hermes still starts at this point, with the line "NOTE: the update is not finished. Run UPDATE.bat once more." until you do.
2. **Second run of `UPDATE.bat`.** This run finishes the update. The newest Hermes core needs Python 3.14, and these installs have Python 3.13, so the core step explains what will happen and asks `Upgrade the portable Python to 3.14.9 now? [y/N]`.

If you answer `y`:

- `python_embedded` is renamed to `python_embedded.old-<version>`. The old folder is kept, not deleted.
- Python 3.14 and Tcl/Tk are downloaded (about 18 MB) and the packages Hermes needs are installed (typically 150 to 300 MB). This usually takes 5 to 15 minutes. Close Hermes first.
- The newest core is then installed and tested.
- If the new core cannot be installed, the upgrade is undone: the old Python folder is renamed back and your core stays as it was.
- If the window is closed or the PC loses power during the upgrade, the next start of Hermes finishes it or undoes it first, without asking again.
- Once Hermes works for you, delete the `python_embedded.old-<version>` folder yourself. The updater never deletes it.

If you answer `N`, nothing changes. Run `UPDATE.bat --core` when you are ready. `UPDATE.bat --yes --core` upgrades without asking.

The first core update of an install made with v1.4.18 or older has no record of the previous core's files, so it keeps a copy of every file it replaces or removes under `.portable\kept\` and tells you how many files that is, where they are and how large the folder is. Delete that folder once Hermes works.

If you ask Hermes in the chat to update the core and the new core needs a newer Python than your folder has, `update_hermes` changes nothing. It tells you to close Hermes and run `UPDATE.bat --core`, because the Python upgrade cannot be done from inside a running Hermes.

## What Updates Never Touch

Neither updater changes:

- `.env` and `cli-config.yaml`
- Your Hermes home (normally `%USERPROFILE%\.hermes`: settings, sessions, custom tools, LM Studio settings, language and other GUI preferences)
- `extensions\`, `node_modules\`, `workflows\` and `workspace\`
- Desktop apps you built in `apps\desktop\release\`

`python_embedded\` changes only when a core update installs the packages that core needs, and in the Python upgrade above, which keeps the old folder.

## How Often Should I Check?

| Your preference | Suggested routine |
|---|---|
| **Stable and low-maintenance** | Run `UPDATE.bat` when a release, fix or security notice is published. Answer `N` to the core question if you want to leave the core alone. |
| **Normally current** | Run `UPDATE.bat` every week or two |
| **Newest upstream changes** | Ask Hermes to check the core whenever you like, even daily; install when you are ready to restart and verify your workflows |

Most users do not need daily updates.

## What Happens If I Run the Portable Updater Later?

Nothing is moved back. The wrapper update replaces only wrapper files, and it does not reset the Hermes core to an older "tested" version. If you moved the core to a newer upstream version earlier, a later `UPDATE.bat` leaves it at that version. The core changes only when you answer `y` to the core question, run `UPDATE.bat --core`, or ask Hermes to update it.

`hermes.bat update` runs the Portable Hermes updater described on this page, not upstream's own updater. If something else replaces or removes a portable file (for example upstream's own `hermes update`), every launch quietly restores it.

## Quick Answers

**Do I have to update both parts?**

No. `UPDATE.bat` always does the wrapper step, and the core step is optional. Answer `N` to the core question, or run `UPDATE.bat --no-core`.

**Can I check the core without changing files?**

Yes. Ask Hermes to check and explicitly say not to install anything yet.

**Can I update while Hermes is open?**

Close Hermes and any gateways before you run `UPDATE.bat`. You can also ask Hermes in the chat to update the core, then restart Hermes when it finishes.

**Will an update erase my settings or custom tools?**

No. Neither updater touches the folders and files listed under "What Updates Never Touch". If you edited a file that ships with Portable Hermes or with the core, an update replaces it and keeps your copy under `.portable\kept\`. Keeping a separate backup of irreplaceable personal data is still good practice.

**What if an update fails or is interrupted?**

A failed update puts the previous files back. An interrupted one is finished or undone the next time you start Hermes, before Hermes itself runs. Updates can still fail, for example when a file is locked or the internet connection drops. In that case the previous files are put back, and you can run `UPDATE.bat` again.

**Which should I run first?**

`UPDATE.bat` handles the order for you: wrapper first, then the optional core step.

**I run Portable Hermes from a Git clone. Does this apply?**

Partly. Since v1.6.0 the repository contains only Portable Hermes itself, and `START.bat` downloads the Hermes core into a clone just as it does for the release ZIP. In a clone:

- Update Portable Hermes itself with `git pull`. Step 1 of `UPDATE.bat` only reminds you of that.
- Step 2 of `UPDATE.bat` (the Hermes core) works exactly as described above.
- Never run `git clean -x` (for example `git clean -fdx`) in a clone you use. The installed core, the portable Python and your own files (`.env`, `workspace\`, `workflows\`, `extensions\`, `tools\custom`) live in that folder as files git ignores, and that command deletes them.

If an update reports a locked file, close all Hermes processes and gateways, then retry. See [[Troubleshooting]] for more help.
