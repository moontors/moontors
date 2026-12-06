<p align="center">
  <img src=".github/assets/icon.png" alt="Moontors" width="112">
</p>

<h1 align="center">Moontors</h1>

<p align="center">
  <strong>Many agents. Every project. One board.</strong><br>
  Run Claude Code, Codex, Gemini CLI, Grok Build and OpenCode side by side, across all your projects, on macOS, Windows and Linux. A free agentic development environment (ADE), built around your agents rather than your files, that keeps all of them in view and working in the background.
</p>

<p align="center">
  <a href="https://github.com/moontors/moontors/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/moontors/moontors?label=release&color=7c5cff"></a>
  <img alt="macOS, Windows and Linux" src="https://img.shields.io/badge/platforms-macOS%20%C2%B7%20Windows%20%C2%B7%20Linux-1f2937">
  <a href="https://github.com/moontors/moontors/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/moontors/moontors/total?color=1f2937"></a>
</p>

<p align="center">
  <a href="https://github.com/moontors/moontors/releases/latest"><strong>Download</strong></a> ·
  <a href="https://github.com/moontors/moontors/issues/new/choose">Report a bug</a> ·
  <a href="https://github.com/moontors/moontors/issues/new/choose">Request a feature</a>
</p>

<p align="center">
  <a href="https://moontors.com"><picture><source type="image/avif" srcset=".github/assets/hero.avif"><img src=".github/assets/hero.webp" alt="Several agents at work on the Moontors board at once, and on a phone paired beside it." width="100%"></picture></a>
</p>

---

Moontors is an **ADE, an agentic development environment**: a desktop app for macOS, Windows and
Linux where you direct AI coding agents instead of typing every line yourself. It runs **Claude
Code**, **Codex**, **Gemini CLI**, **Grok Build** and **OpenCode** side by side. Every session sits
on one board, streaming its work live, so you can follow them all, answer the one that needs you,
and review what each one changed without leaving the app. A background service runs the agents, so
they keep working when the window is closed.

> **Early preview.** Moontors is at 0.x. It's ready for daily use, but expect rough edges, and
> please [tell us](https://github.com/moontors/moontors/issues/new/choose) when you find one.

## Features

- **Every session on one board.** Claude Code, Codex, Gemini CLI, Grok Build and OpenCode sessions
  side by side, each card showing its transcript live. Sort them into your own sections; the header
  counts the sessions running, waiting for you, with an action denied or an error, and finished but
  not yet seen, and a click on one goes to the next.
- **The board on its own screen.** For two screens, **Board in its own window** moves the board to a
  window of its own, and this one keeps the session you're in: click a card there to show its
  session here. Each window keeps its own board settings.
- **Talk to agents as you would to people.** Reply to any row of a transcript, send while the agent
  works, what it can't take yet waiting in the session's queue, have the agent rephrase your draft
  first, and let your sessions message each other: a Claude Code session can hand work to a Codex
  session and hear back.
- **Your words wait for you.** What you're writing stays with its session when you switch to
  another, quitting asks first, and Up and Down bring back what you've sent.
- **The whole transcript, always.** Every turn stays in the session, readable from its start,
  however often the agent compacts its context.
- **Keeps working without you.** Sessions run in a background service, not in the window, so they
  carry on when you close it. While Moontors is open, a desktop notification tells you when a
  session needs you, runs into trouble or is done, or a whole group of sessions is, and it goes
  once it no longer needs you.
- **Your sessions on your phone.** The [Android app](https://play.google.com/store/apps/details?id=com.moontors.mobile) or the [iPhone app](https://apps.apple.com/app/id6824488067) pairs with Moontors on your computer
  once, by scanning the code it shows or typing it, then shows the board and every session: follow
  them, answer their questions and permission requests, and reply, away from your desk. It reaches
  your computer directly, on the same network or through Tailscale.
- **You decide what agents may do.** Permission modes from Manual to Bypass, changed as you go,
  with Allow and Deny right in the transcript.
- **A worktree per task.** Add a folder as a project, and its button starts a session in a click or
  two, on the branch or worktree you pick. A session can work in its own git worktree, on a new
  branch if you name one, with the files it needs copied in, and archiving it asks before anything
  is removed.
- **The Git view.** Each session's repository as a graph, every branch in a lane of its own and each
  agent's commit the moment it lands. Find a commit as you type, and see which commits git verified
  as signed. Check out, branch, merge, rebase, cherry-pick, tag, stash, fetch, pull and push from
  right-click menus.
- **Every file at hand.** Files opens the session's folder as a tree beside an editor. Go to File
  (Cmd+P, or Ctrl+P) finds a file by a few letters of its name, Find in Files searches and replaces
  across the folder, right-click menus make, move, copy, rename and delete files, and images, PDFs
  and more preview in their tab.
- **A terminal beside the agent.** Shells in a session's folder, or a project's, in tabs that every
  session working in that folder shares, and that keep running when you close the window. An
  agent's shell block runs where it is, in a terminal under the block, from ▶ beside it.
- **A browser for your agents.** Each session's agent drives a browser of its own: it opens pages,
  reads them and clicks in them, and reads their console, requests and storage as a developer's
  tools do. You watch the page live beside the session and use it at any time, on your computer
  and your phone.
- **Notes.** Plain text of your own, kept on your computer and never in your project: one for every
  project and session, one for each project and one for each session, side by side. The agents never
  read them.
- **A time tracker.** Time several tasks at once, keep past lists archived, and have a session's
  agent start and stop a task's timer when you ask it to. Timers keep counting with the window
  closed and across a restart, and your phone shows the same list.
- **Review as you go.** The session's changes hunk by hunk in the Git view, to stage, discard and
  commit, edits in the transcript coloured as the editor colours code, and a file editor that
  follows the agent's changes as it works, and asks instead of overwriting when you've both changed
  a file.
- **The agents' own commands.** Each agent's slash commands work in Moontors, apart from those
  that only make sense in a terminal, along with `/rewind`, `/compact`, side questions, subtasks,
  forks, `/export` and `@` file mentions.
- **Your setup, as it is.** Your agents' settings, MCP servers, skills and commands reach Moontors'
  sessions, and Moontors changes your configuration files only when you add an MCP server to a
  project or remove one.
- **Several accounts for each agent.** Sign each agent in with your own plan, API key or cloud, to
  more than one account if you like, your team's and your own, and switch between them in Profile
  or on your phone. Each session goes on with its conversation on the new account as soon as it's
  at rest, never in the middle of a turn, unless you've pinned it to an account of its own.
- **Usage at a glance.** A context meter on every card, token usage, and your account's limits,
  with a ring by Profile for each one near its end.
- **Private by design.** No Moontors account needed. Moontors keeps your sessions on your computer,
  counts how it's used and its errors without them, which you can turn off, and each agent talks to
  its own vendor, to the services and MCP servers you set it up with, and to any site its own tools
  reach, just as it would in your terminal.

## Download

Get the newest version from the **[latest release](https://github.com/moontors/moontors/releases/latest)**.

| Platform | Download                                                                 | Requires                    |
| -------- | ------------------------------------------------------------------------ | --------------------------- |
| macOS    | the `.dmg` ending in `-arm64` for Apple silicon, the other one for Intel | macOS 13 Ventura or later   |
| Windows  | `Moontors-Setup-<version>.exe`                                           | Windows 10 or later, x64    |
| Linux    | `Moontors-x86_64.AppImage`, or the `.deb` for Ubuntu and Debian          | x86-64 Linux with a desktop |

Moontors downloads and verifies each agent's own program the first time you use it. You'll also
want [git](https://git-scm.com) 2.23 or later: Moontors uses it for the Git view and worktree
sessions. On Windows that's [Git for Windows](https://gitforwindows.org), which also gives Claude
Code its Bash; without it, Claude Code runs commands in PowerShell.

On your phone, get **[Moontors for Android](https://play.google.com/store/apps/details?id=com.moontors.mobile)** from Google Play or **[Moontors for iPhone](https://apps.apple.com/app/id6824488067)** from the App Store, and pair it from **Phones**
in Moontors on your computer.

### First launch

- **macOS:** open the `.dmg` and drag Moontors to Applications.
- **Windows:** run the installer. Until Moontors' Windows builds are signed, SmartScreen may warn
  about an unrecognized app: choose **More info**, then **Run anyway**. Windows 11's Smart App
  Control, when it's on, blocks unsigned apps outright.
- **Linux:** make the AppImage executable (`chmod +x Moontors-x86_64.AppImage`) and run it, or
  install the `.deb` with `sudo apt install ./<file>.deb`.
  - The AppImage needs FUSE. Without it, start it with `--appimage-extract-and-run`.
  - On systems that block the user namespaces Chromium's sandbox needs, such as Ubuntu 24.04, the
    AppImage runs with Chromium's sandbox off, and says so once. The `.deb` keeps the sandbox on.

The first time it opens, Moontors opens on a welcome session, ready for your first message,
where OpenCode's free model answers from your network: OpenCode on its free models, with no
sign-in. Its transcript first says what the free models mean,
with **Sign in to OpenCode** beside it for your own account. Under that are three prompts to try:
**Make a web page**, **Find an idea** and **What can you do?**. Each sends its words for you as
your first message, and they're gone once you've sent one, theirs or your own. OpenCode limits its
free models for a whole network's address, so where the free model doesn't answer, as on an
office's, a school's or a VPN's address that has reached the limit, or offline, Moontors makes no
welcome session and doesn't try again at a later launch.

## Getting started

1. **Try the welcome session:** Moontors opens on one the first time, on OpenCode's free models,
   with no sign-in, where they answer from your network. Pick one of its three prompts, or type a task into it and send.
2. **Sign in to a provider:** with your Claude, ChatGPT or grok.com account in the browser, with an
   API key, which Moontors keeps encrypted in its own store, under a key in your system's keychain, or through Amazon Bedrock, Google
   Cloud's Vertex AI or Microsoft Foundry where the agent offers it. Gemini CLI takes a Gemini API
   key or Vertex AI, as Google doesn't let personal accounts sign in to it through the browser.
3. **Create a session:** pick a project folder, choose an agent and a model, and give it a task.
4. **Follow along on the board.** Open any session to read its full transcript, answer its
   questions, or review its changes.
5. **Take it with you, if you like:** choose **Phones**, then **Pair a phone**, and pair the
   [Android app](https://play.google.com/store/apps/details?id=com.moontors.mobile) or the [iPhone app](https://apps.apple.com/app/id6824488067) by the code your computer shows.

## Updates

Moontors checks for a new version when it starts and every 4 hours, sooner again after a check
that failed on the network, and downloads it in the background. When it's ready, Moontors offers **Restart to update**. Choose it when it suits you:
Moontors waits for running work to finish, installs the update and reopens. It says first if that
ends a running terminal, and asks before it discards unsaved edits. To look at once, choose
**Check for Updates…**: in the Moontors menu on macOS, and in Help on Windows and Linux.

- The AppImage updates itself: it deletes the old file, then moves the new one into its place, so if
  that move fails (a full disk, or the machine stopping in between), download it again.
- The `.deb` asks for your password to update. It isn't signed, so only the download's checksum is
  checked, and if a package it needs is missing, apt may add or remove packages to fix that.

## Questions

**What is an agentic development environment (ADE)?**
It's where you work with AI coding agents rather than only an editor. You start agents on tasks,
follow their progress, answer their questions and permission requests, and review their changes.
Moontors does that for several agents at once, from different vendors, in one window.

**Does Moontors replace Claude Code, Codex, Gemini CLI, Grok Build or OpenCode?**
No. Moontors runs each vendor's own official agent, so you get the same agent, signed in with your
own account and using your own settings, MCP servers and skills, with a desktop app around it.

**Is Moontors free?**
Yes. Moontors is free to use, with no account. You use your own plan or API key with each agent's
vendor, or a cloud that runs the agent.

**What do I need to use it?**
An account with the agent's vendor, or a cloud that runs it: a Claude subscription or an Anthropic
API key for Claude Code, a ChatGPT plan or an OpenAI API key for Codex, a Gemini API key for
Gemini CLI, a grok.com account or an xAI API key for Grok Build, and for OpenCode, none for its
free models or an account with the model provider you use with it; or Amazon Bedrock for Claude
Code and Codex, Google Cloud's Vertex AI for Claude Code, Codex and Gemini CLI, and Microsoft
Foundry for Claude Code. Moontors itself is free.

**Can several agents work on the same repository?**
Yes. Each session can work in its own git worktree, on a branch of its own if you name one, so
agents don't step on each other's changes, and you review and merge each branch as you would
anyone's.

**Is there a phone app?**
Yes, for Android, on [Google Play](https://play.google.com/store/apps/details?id=com.moontors.mobile), and for the iPhone, on the [App Store](https://apps.apple.com/app/id6824488067). It pairs with Moontors on your computer and works on
the same sessions: the board, the transcripts, answering questions and permission requests, and
replying.

**Does Moontors see my code?**
No. Each agent talks to its own vendor, to the services and MCP servers you set it up with, and to
any site its own tools reach, as it would in your terminal, and Moontors keeps your sessions on your
computer. Moontors' server holds only what an optional Moontors account needs, never your code or
your sessions: your phone's link through its relay, and its notifications, are encrypted so the
server can't read them. It also carries a Quick feedback report to Moontors' makers by email, with
no account needed: what you write, the files you add, and with a bug report, Moontors' logs, which
you can open first or take off.

## Feedback and support

- **Quick feedback**, at the right end of the bar across the window's top or in the Help menu,
  sends a bug report or a feature request from Moontors itself, with screenshots and files, and for
  a bug, Moontors' logs. No account needed.
- **Found a bug?** [Open an issue](https://github.com/moontors/moontors/issues/new/choose) and
  include the build line from Moontors' **About** window or `/status`. It names your exact version.
- **Have an idea?** [Request a feature](https://github.com/moontors/moontors/issues/new/choose).
- **Anything else:** [hello@moontors.com](mailto:hello@moontors.com).

## Privacy and terms

Moontors needs no account, and counts how it's used and its errors, never your code, prompts or
sessions, which you can turn off. The [Privacy Policy](PRIVACY.md) says exactly what it keeps,
where, what it sends, and what reaches the internet. Use of Moontors is governed by the
[Terms of Use](TERMS.md). The open-source software Moontors includes, and its licenses, are listed
in the [third-party notices](https://moontors.com/policies/notices/).

---

<sub>© 2026 Moontors. All rights reserved. Moontors is an independent agentic development
environment, not affiliated with or endorsed by Anthropic, OpenAI, Google, xAI or Anomaly. Claude
Code, Codex, Gemini CLI, Grok Build and OpenCode are trademarks of their respective owners.</sub>
