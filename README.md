# Self-Deployed Dev Agent: beta

You tell it "I want to make X", and AI agents running on your own PC make it: games, web pages, 3D
models, pictures, voices, music and video edits. Each project is a chat with a **lead** agent. The lead
plans the work and hands small tasks to helper agents.

This repository hosts the **Windows beta builds** and the **issue tracker for testers**. Thanks for
helping test it.

## What you need

- Windows 10 or 11, 64-bit
- An NVIDIA graphics card with 4 GB or more of video memory (12–16 GB is best) and a recent driver (CUDA 12.4 or later)
- 8 GB of RAM (24 GB or more is best: the default model on 12–16 GB cards runs at full speed from 24 GB) and about 60 GB of free disk space
- Optional: a Claude subscription to use as the "advisor", or a free advisor you connect in Settings

## Install

1. Open the newest release under **Releases** on the right.
2. Download `self-deployed-dev-agent.exe` and its `.sha256` file.
3. Optional but recommended: check the file. In PowerShell, in your Downloads folder, run:
   `Get-FileHash .\self-deployed-dev-agent.exe -Algorithm SHA256`
   The hash it prints must match the one in the `.sha256` file and the release notes.
4. Run the exe. The beta isn't code-signed yet, so Windows may show **"Windows protected your PC"**.
   Click **More info**, then **Run anyway**. Only do this for a file whose hash you checked.
5. Setup (the ⚙ in the sidebar) checks your PC, installs the AI model that fits your graphics card, and
   tests it. The first time this downloads the model, up to about 36 GB, which can take a while.

**To update:** download the new exe and run it. Your projects and settings stay where they are.

## What to try

- A small game: "make a tiny platformer with a coin counter".
- A web page: "a to-do list web app".
- A 3D model, a picture, a voice-over, or a short video edit from your own clips.
- Tell the agents what you think while they work. You don't have to wait for them.

When an agent wants to run a command, a card asks you to allow it. If you're unsure what a card means,
say so in an issue. That's useful feedback too.

## Reporting problems and ideas

- **Discord:** post in the test group's channel.
- **Here:** open an [issue](../../issues/new/choose) and pick "Bug" or "Idea".

Helpful details: the app version (Settings → About), what you asked for, what happened, and what you
expected. Screenshots help.

**Before you attach a log or screenshot,** check it for anything private. Logs contain file paths and
project names, and everything in this repository is public.

## Known issues

See [KNOWN-ISSUES.md](KNOWN-ISSUES.md).

## Terms

This beta is not open source. You may install and use the copy you were given (what you make with it
is yours), but don't copy, share or redistribute it. It's provided as-is with no warranty. The full
terms are in [LICENSE](LICENSE). Third-party components keep their own licences; see
THIRD-PARTY-LICENSES.txt in each release.
