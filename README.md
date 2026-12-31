<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/speeddeamons/plaiglass-deck/main/logo-dark.png">
    <img alt="plAIglass Deck" src="https://raw.githubusercontent.com/speeddeamons/plaiglass-deck/main/logo-light.png" width="440">
  </picture>
</p>

<p align="center">
  <b>A Windows terminal for Claude Code.</b><br>
  Your sessions keep running when you close the window, and plAIglass Deck shows you which Claude is waiting on you.
</p>

<p align="center">
  <a href="https://github.com/speeddeamons/plaiglass-deck/releases/latest"><img alt="The latest release" src="https://img.shields.io/github/v/release/speeddeamons/plaiglass-deck?style=flat-square&label=release&labelColor=0E0C13&color=E34234"></a>
  <img alt="Windows 10 and 11, x64" src="https://img.shields.io/badge/Windows-10%20%C2%B7%2011%20%C2%B7%20x64-3FE6D6?style=flat-square&labelColor=0E0C13">
  <img alt="No administrator rights" src="https://img.shields.io/badge/install-no%20admin%20rights-8C8597?style=flat-square&labelColor=0E0C13">
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/speeddeamons/plaiglass-deck/main/screen-dark.png">
  <img alt="plAIglass Deck with two Claude Code panes, one asking for approval to run the tests and one at work with three subagents, above a PowerShell pane that has just run them; the switch in the title bar says how many need you, and the rail at the left says it of each pane in a word, with the approval and a question to answer at its foot" src="https://raw.githubusercontent.com/speeddeamons/plaiglass-deck/main/screen-light.png" width="100%">
</picture>

- **Panes that outlive the window.** Split PowerShell 7 panes, group them in tabs and workspaces, and start Claude Code
  in as many as you like. Close the window and everything keeps running. After an update or a restart, your layout
  comes back and each Claude picks up its conversation.
- **Needs you.** The foot of the rail lists every Claude waiting for your approval or your answer, and under *New* every
  finished turn you have not looked at yet and every command you asked to be told about. Approve a command, answer a
  question or read a plan right there, without leaving what you are doing. `Ctrl Shift J` takes you to the one that has
  waited longest. While the window is not in front, or nobody is at the PC, Windows notifies you of what needs you, and
  what finishes waits there until you are back.
- **Your other Claudes too.** One that runs in Windows Terminal, VS Code or another window is there as well, once it
  waits for you or is done, with what it asks or said last. One press takes you to its window, and in Windows Terminal to
  its tab.
- **The Swarm.** One page for every Claude on your PC and the subagents each has started, wherever they run, in the
  order you act: who needs you, answered right there; what is new, with the first line of each report and what your
  Claude said last; who is working, and at what; and what is done. Press a line, and the whole report stands beside what
  that subagent was asked; `Space` goes through all that is new, one after another. The switch at the top of the window
  leads there from your panes, and has how many wait for you.
- **The Map.** The same Claudes along the day, on the third side of that switch: each is a line, and each subagent a bar
  from when it was started until it came back, so you see who started whom, what ran side by side and what is still
  running. Press a bar, and what the Swarm says of it stands below; whoever needs you is answered there.
- **Subagents by name.** The header of a Claude's pane says how many subagents it has at work and how many are new, the
  Swarm lists them by name, and a request says which one asks. *Stop…*, at the top of the Swarm, names each Claude at
  work: stop its subagents and let it go on, stop it with them, or stop everything.
- **New Claude**, on top of the rail, starts one in a folder you have open or in another, or with options: the model, the
  permission mode, an agent, or a conversation from Claude Code's history.
- **Everything from the keyboard.** A command palette for every command and setting, find in a pane, keyboard
  selection, clickable links and `file:line`, drag and drop, and twelve themes in six light and dark pairs.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/speeddeamons/plaiglass-deck/main/swarm-dark.png">
  <img alt="The Swarm in the place of the panes: one Claude asks for approval to run the tests; one has finished and asks whether to merge, and its four subagents are back, each with the first line of its report; one has three subagents at work, and the Swarm says what each is doing" src="https://raw.githubusercontent.com/speeddeamons/plaiglass-deck/main/swarm-light.png" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/speeddeamons/plaiglass-deck/main/map-dark.png">
  <img alt="The Map of the same Claudes along the day: each Claude is a line, and under it a bar for each subagent from its start to its end; four have come back one after another, three are still running up to the line that marks now" src="https://raw.githubusercontent.com/speeddeamons/plaiglass-deck/main/map-light.png" width="100%">
</picture>

<img alt="The same window in all twelve themes, each dark theme above its light pair: Graphite and Porcelain, Espresso and Cappuccino, Midnight and Paper, Neon and Xenon, Phosphor and Celadon, Cinnabar and Bone" src="https://raw.githubusercontent.com/speeddeamons/plaiglass-deck/main/themes.png" width="100%">

## Install

You need Windows 10 or 11 (x64). Run this in any PowerShell, including the one that comes with Windows:

```powershell
irm https://github.com/speeddeamons/plaiglass-deck/releases/latest/download/install.ps1 | iex
```

The command:

1. **Checks for PowerShell 7**, which the panes run in, and **the WebView2 runtime**, which draws the window (Windows 11
   has it). If either is missing, it shows you the `winget` command that installs it and runs it only if you say yes.
   Without winget, or if you say no, it tells you where to get it and stops; run the command again once it is there.
2. **Downloads the release** (about 3 MB) and checks it against the SHA-256 checksum published with it.
3. **Downloads the Node.js that plAIglass Deck runs on** (about 40 MB, once) from nodejs.org, and checks it against the
   version, checksum and signature the release pins. Any Node.js you already have is left alone.
4. **Installs for you alone, without administrator rights**, into `%LOCALAPPDATA%\Programs\plaiglass-deck`. You get
   **plAIglass Deck** in the Start menu, the `plaiglass-deck` command on your PATH and an entry in Settings › Apps.
5. **Opens the window once, hidden**, to make sure it can draw. If it cannot, the command undoes the install and says
   why.

With an earlier plAIglass Deck installed, the same command updates it, and asks first if a session is running.

Claude Code is optional: without it, plAIglass Deck is a terminal, and the rail's foot lists only your commands.

<details>
<summary>Installing from the zip instead</summary>

Download `plaiglass-deck-0.5.0-win-x64.zip` from
[the latest release](https://github.com/speeddeamons/plaiglass-deck/releases/latest), then run:

```powershell
Expand-Archive plaiglass-deck-0.5.0-win-x64.zip -DestinationPath plaiglass-deck-0.5.0-win-x64
Get-ChildItem plaiglass-deck-0.5.0-win-x64 -Recurse | Unblock-File
pwsh -ExecutionPolicy Bypass -File .\plaiglass-deck-0.5.0-win-x64\plaiglass-deck\install.ps1
```

The zip holds only the installer. Once plAIglass Deck is installed it updates itself, and you can delete the zip.

</details>

## Getting started

Open **plAIglass Deck** from the Start menu, or type `plaiglass-deck` in a new terminal.

The first time, a welcome page walks you through three steps:

1. **Claude Code.** It says whether it found Claude Code. If it did not, it shows Claude Code's own installer command.
2. **Read and answer each Claude from Needs you.** Turned on, every Claude you start in plAIglass Deck gets a small
   hook for that session, which brings what it is asking for, and what it last said, to Needs you, and takes your
   answer back. Without it, a current Claude Code still says whether it is working, waiting or finished, and which
   subagents it has at work, but not which of them asks, and you answer in its pane; an older one is read off the
   screen. Nothing is added to Claude Code's own settings, so a Claude you run anywhere else is exactly as it was.
   Turn it on or off any time in Settings › Claude Code.
3. **A look.** Pick one of the six theme pairs.

Then choose *Open a folder…* or *Start in your home folder*, and work.

| | |
| --- | --- |
| Command palette: every command and every setting | `Ctrl Shift P` |
| All keyboard shortcuts | `Ctrl Shift /` |
| Go to what needs you | `Ctrl Shift J` |
| Your panes · The Swarm · The Map | `Ctrl Shift 1` · `Ctrl Shift 2` · `Ctrl Shift 3` |
| New Claude, in the shell in front | `Ctrl Shift L` |
| Split right · Split down | `Alt Shift +` · `Alt Shift −` |
| Move between panes | `Alt` + arrow keys |
| Zoom a pane | `Ctrl Shift Z` |
| New tab · Next tab | `Ctrl Shift T` · `Ctrl Tab` |
| New workspace | `Ctrl Shift N` |
| Find in a pane | `Ctrl Shift F` |
| Copy · Paste | `Ctrl Shift C` · `Ctrl Shift V` |
| Close a pane | `Ctrl Shift W` |
| Settings | `Ctrl ,` |

`Ctrl` or `Alt` with a letter always goes to the program in the pane, because Claude Code and PowerShell use many of
those keys. That is why plAIglass Deck's own shortcuts add `Shift`. The one exception is `Ctrl C` while text is
selected, which copies it. You can change any shortcut in Settings › Keyboard. Right-click a pane, a tab or a row of
the rail for its menu.

## Closing the window

Closing the window asks first and lists what it would stop: closing stops the work, keeps your layout, and each Claude
picks up its conversation next time. *Keep running in the background* closes only the window, so everything keeps
running. Windows notifies you when a Claude needs you, and opening plAIglass Deck again brings you back where you were.

A Claude that was in the middle of its work as the session ended, for this, an update, a sign-out or a power cut, comes back
*Paused*. *Continue* in its pane, or *Continue all* at the foot of the rail, sends it "continue", as if you had typed it. Nothing
is sent without that press, nor to one that has text of yours in its box. One that waited for its usage limit waits for it again.

While a Claude is working, or waits for its usage limit to reset, plAIglass Deck keeps the computer awake. Settings › Panes
can turn that off.

## Updates

plAIglass Deck asks GitHub every hour, and as a window opens, which release is the newest. It does not say which one you
have, nor anything else about you or your work.

1. A new release is downloaded at once (about 3 MB), and *Update ready* at the foot of the rail says so. Nothing installs
   until you say so.
2. Its card says what a restart stops. *Update now* is your yes; *When they finish* installs it as soon as nothing is
   running or half written; *Later* puts the card away for this release. *Cancel* takes back what has not begun.
3. When the release moves to a new Node.js, that is downloaded after your yes (about 40 MB).
4. The session restarts: your layout comes back, each Claude picks up its conversation, and the window says what
   changed.

In a terminal, `plaiglass-deck update` does the same: it says what a restart stops, asks, and stays until the new version is
in and your window is open again. Ctrl C cancels it as long as your panes are open. A script gets one line of JSON instead,
and gives its yes with `--yes`.

Settings › Updates turns the hourly check off, and the download with
it, or installs every release when idle: once nothing is running or half written, you have looked at what has finished,
and you have left the window alone for five minutes.

## Uninstall

In PowerShell, outside plAIglass Deck:

```powershell
plaiglass-deck-uninstall            # asks first; keeps your sessions and settings in ~\.plaiglass-deck
plaiglass-deck-uninstall -Purge     # removes those too
```

Settings › Apps › plAIglass Deck does the same. Claude Code is left exactly as it was: plAIglass Deck never changes
its settings. A taskbar pin you made stays until you unpin it, and clicking it after the uninstall finds nothing to
start.

## The command line

`plaiglass-deck` is also a command for scripts. It can open and arrange panes, send them text, read their screens,
start Claude Code agents and wait on their state. Every command prints JSON. `plaiglass-deck --help` lists them all.

`plaiglass-deck` is a `.cmd` file, so quote any argument that contains `&`, `|`, `^`, `<` or `>`, or it is cut there and
the rest runs as a command. Write `"R&D"` in cmd and `'"R&D"'` in PowerShell. In Git Bash, put three carets before
each one: `'R^^^&D'` (four before a `^`). Arguments with spaces are quoted for you.

## If something goes wrong

- **The install stopped at a prerequisite.** Install what it named and run the command again.
- **It could not get its own Node.js.** Either nodejs.org cannot be reached, or a policy stops programs from running out
  of your user folder. If you have Node.js 26.9 or newer, it runs on that instead and says so. Otherwise it tells you
  what to do: install Node.js from [nodejs.org](https://nodejs.org), or save the file it names and run the installer
  from the release's zip with `-NodeZip <that file>`.
- **Windows refused a file.** Every program the install carries is signed by Microsoft or the OpenJS Foundation, but an
  organisation's policy (Smart App Control, AppLocker) can still refuse one. The installer names the file, installs
  nothing, and leaves the version you had in place.
- **Nothing opens.** Type `plaiglass-deck` in a terminal: it prints what went wrong. Each session's log is in
  `%USERPROFILE%\.plaiglass-deck\sessions\<name>\`.
- **It looks stuck after an update.** Close it and open it again. The session comes back where it was.

Some limits to know about: plAIglass Deck runs on 64-bit Windows only, and its panes run PowerShell 7. If the session
server restarts (after an update, after you sign out of Windows, or when it is recovered after a crash), the shells in
your panes start again. Your layout, folders, recent output and Claude conversations come back. The Swarm lists the
Claudes that keep their files in your usual Claude Code folder: one in WSL, or one with a configuration folder of its
own, is not in it, and one that a script runs is only once it has a subagent.

## Your files and privacy

Everything plAIglass Deck keeps is in `%USERPROFILE%\.plaiglass-deck`, readable only by you: your settings
(`config.json`), your shortcuts (`keybindings.json`), what of the Swarm you have read, put away or still have to see, by
ids and times and without a word of it (`swarm.json`), and each session's layout, window place, Claude conversation ids,
recent output and logs.

plAIglass Deck sends nothing about your work anywhere. The update check asks which release is the newest, and does not
say which one you have. It never changes Claude Code's settings: its hook and its skill reach only the Claudes started in
its own panes, and only while the hook is on.

To list the Claudes you run and their subagents, it looks at Claude Code's own files on your PC, every ten seconds, and
every second while the Swarm or the Map is open: which Claudes run, what each is doing and said last, and what its subagents were
asked, do and brought back. It changes none of these files, and keeps nothing of what is in them but whose reports you
have read, by Claude's ids for them, and when. *Claudes in other windows*, in Settings › Needs you and alerts, turns this
off; it then looks only while one of these two is open.

## Licence

plAIglass Deck is **proprietary and not open source**. Copyright © 2026 Andrei Arad. All rights reserved.

You may install and run an official release on your own machines and for your own purposes, including at work. An
official release is one published at [speeddeamons/plaiglass-deck](https://github.com/speeddeamons/plaiglass-deck)
whose checksum matches the one published beside it. Anything else needs prior written consent, including
redistributing it, modifying it, building on it, running it as part of a service you provide to others, or recovering
its source. Write to [aradandrei95@gmail.com](mailto:aradandrei95@gmail.com) to ask.

A release holds the program in executable form, not its source. The full terms are in `LICENSE`, and third-party
material is listed in `THIRD-PARTY-NOTICES.md`; both come with the app.
