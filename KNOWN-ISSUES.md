# Known issues (beta 12)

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
- **New picture models:** the first picture with Ming-Image asks to download about 19 GB (you can pick the lighter Z-Image, about 12 GB, instead).
- **Fast loading (Advanced) is experimental.** It reads long prompts about twice as fast but reserves about 28 GB of Windows' memory, and Windows may grow its page file. If your PC slows down, set Loading back to Auto and restart the model.
- **Preview** opens a web project's built page; if it says "Build it first", ask the lead in the chat to build the project, then press Preview again.
- **Picture edits need Ming-Image.** Edits like "make the door red" only work with Ming-Image (about 19 GB, asked
  first). Without it, the other picture models can add things but may not change colours; the lead stops after two tries.
- **Pictures to 3D** asks you to accept the DINOv3 licence and download about 9 GB the first time. Nothing happens until you answer.
  Each 3D model takes about 2–3 minutes on a 16 GB RTX 5080 and 3–4 minutes on a 12 GB card (plus the download the first time). The fast mode (Pixal3D) downloads about 7.5 GB the first time it's used, without asking again.
- **Low RAM after picture tools:** on 32 GB PCs with other apps open, reloading the model after a picture or 3D tool
  can leave very little RAM free. It has worked in testing; if your PC slows down, close other apps or lend the graphics card instead.
- **Your own servers with your own certificate:** a server whose certificate comes from your own CA works once that
  CA is in the Windows certificate store. Restart the app after adding the CA. Servers with a normal public
  certificate (for example a Tailscale https name) work right away.
- **Privacy filter (Standard):** some commands are checked twice, once by the cloud judge on a copy with details hidden and
  once by this PC's model. If neither copy can be checked, the agent gets the command back and rewrites it; you're not asked.
- **Pictures the agents open aren't masked.** Text sent to a cloud AI has personal details hidden, but a picture of that text (e.g. a screenshot) is only redrawn without photo details. This is the same as the `look` tool. Use a Private project for anything sensitive.
