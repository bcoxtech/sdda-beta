# Known issues (beta 1)

- **Desktop apps (Tauri) can't be built until 16 December 2026.** A library they need has only one usable
  version, and it's too new for the app's 14-day safety rule. The agents build the web version and tell you
  the date. Ask again after it.
- **History → Restore is switched off on Windows** for now. Project history is still saved.
- **The first model download is large** (up to about 36 GB) and can take a while on a slow connection.
- **Low graphics memory:** on a 16 GB card with many other apps open, the model may start with a smaller
  context. This hasn't been fully tested yet; tell us what you see.
- **Unity:** the first time, the app may install Unity's command-line tool. Unity may also ask you to sign
  in through Settings.
- **The app isn't code-signed yet,** so Windows shows a warning on first run (see the README).
- **Without a Claude advisor, you OK each command yourself.** The app checks every command the agents want to run. With your Claude (or a free cloud advisor, Settings → Advisor) connected, the advisor answers in a second or two; with none connected, the card waits for you. Expect a few per project.
- **First-time setup was tested on Linux; on Windows it was tested on an existing install.** If "Set up everything" stalls or a download shows no progress, please report it.
- **32 GB PCs fill their RAM while the default model works** (on 12–16 GB graphics cards). It keeps running at full speed, but big programs open at the same time (game engines, editors) can slow down. Close what you don't need while the agents work. A lighter model option is coming in the next beta update.
- **Preview** opens a web project's built page; if it says "Build it first", ask the lead in the chat to build the project, then press Preview again.
- A project can stay marked "busy" in the project list for a while after the agents finish. The chat shows the real state; reopening the project clears it.
