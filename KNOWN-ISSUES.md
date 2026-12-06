# Known issues (beta 2)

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
- **RAM use of the default model:** Auto loads it the lighter way, which keeps several GB of RAM free on 32 GB PCs with 16 GB graphics cards. On 12 GB cards (more of the model sits in RAM) and on 16–24 GB PCs this hasn't been measured yet; tell us how much RAM is free while the agents work.
- **Fast loading (Advanced) is experimental.** It reads long prompts about twice as fast but reserves about 28 GB of Windows' memory, and Windows may grow its page file. If your PC slows down, set Loading back to Auto and restart the model.
- **Preview** opens a web project's built page; if it says "Build it first", ask the lead in the chat to build the project, then press Preview again.
- **"Package scan held: scan didn't finish … couldn't open .git (Access is denied)":** some projects can't be scanned on Windows, so the agents' helpers stay paused. A fix is coming in the next update. Until then, **Run once anyway** lets your own run, preview or export through; starting a new project also works.
- A project can stay marked "busy" in the project list for a while after the agents finish. The chat shows the real state; reopening the project clears it.
