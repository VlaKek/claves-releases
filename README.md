**English** · [Русский](README.ru.md)

<div align="center">

<img src="images/icon.png" width="96" alt="">

# Claves

**One workspace. Infinite interfaces.**

A desktop app that gives each of your projects a screen of its own:<br>a bot, a site, a server, any folder of scripts.

| macOS | Windows | Linux |
|:---:|:---:|:---:|
| **[Download](https://github.com/VlaKek/claves-releases/releases/latest/download/Claves_macOS.dmg)** | **[Download](https://github.com/VlaKek/claves-releases/releases/latest/download/Claves_Windows-setup.exe)** | **[Choose a package](#linux)** |
| 13.3 or newer | 10 and 11, 64-bit | x86-64 |

<sub>Free for individuals. Organizations need an [extended license](#license).<br>The source code is closed: this page is for downloads and bug reports.</sub>

</div>

https://github.com/user-attachments/assets/a4166663-1f70-4b1f-a758-fa2060d0c1f9

<p align="center"><img src="images/radio.en.png" width="840" alt="Claves with a night radio: the night's broadcast drawn as a record, the track that plays now and requests from listeners"></p>
<p align="center">
<a href="images/game-server.en.png"><img src="images/game-server.en.png" width="49%" alt="Claves with a game server: its island with the players on it, the load of the server and its last events"></a>
<a href="images/mountain-hut.en.png"><img src="images/mountain-hut.en.png" width="49%" alt="Claves with a mountain hut: every bed for every night of the season as a dot, and today's guests, wind and stores"></a>
</p>
<p align="center"><sub>One app, three made-up projects: a night radio, a game server and a mountain hut.<br>The record and the island are custom blocks, code that an agent writes for one project.<br>The hut is made of Claves's own blocks.</sub></p>

## What it does

- **A screen for each project.** Its numbers, its last runs and the buttons it needs, in a look made for it.
- **Designed by an AI, checked by Claves.** Ask for a new screen in plain words. Claves checks the design before it
  shows it and keeps the earlier ones, so you can go back.
- **Nothing runs without your yes.** A folder runs nothing until you trust it. You see each command in full, and it
  runs only after you allow it.
- **Your AI, or none.** Connect Anthropic, OpenAI, Google Gemini or OpenRouter with your own key, or Ollama without one,
  and set a daily spending limit. Claude Code, Codex and other agents connect over MCP: at first they can only read your
  projects, and you set their rights in each one.
- **On a schedule.** Turn on a project's tasks, and your system runs them even while Claves is closed.

<p align="center">
<a href="images/command.en.png"><img src="images/command.en.png" width="49%" alt="A question before a command: it shows the exact command and the buttons Cancel and Go ahead"></a>
<a href="images/agent.en.png"><img src="images/agent.en.png" width="49%" alt="A question about a new design that Claude Code proposes for a project"></a>
</p>
<p align="center"><sub>The question before a command, and the one before an agent's new design.</sub></p>

## Install

Claves is not signed by Apple or Microsoft yet, so your system asks you to confirm the first start. Download it only
from this page. After that it updates itself: it checks for a new version when it starts and then once a day, and
installs it only after your click.

### macOS

1. Open `Claves_macOS.dmg` and drag Claves to Applications.
2. Open Claves. macOS says it could not check the app: press **Done**.
3. Open System Settings, then Privacy & Security, scroll down, press **Open Anyway** next to Claves and confirm with your
   password or Touch ID. From then on it opens normally.

It runs on Apple Silicon and Intel. No Open Anyway button? Open Claves once more, then look in Privacy & Security
again. [Apple's page about it](https://support.apple.com/guide/mac-help/mh40616/mac).

### Windows

1. Run `Claves_Windows-setup.exe`. It installs Claves for your user only, without administrator rights. If Edge holds the
   download back, press **…** next to it, then **Keep**, **Show more**, **Keep anyway**.
2. If a blue window says "Windows protected your PC", press **More info**, then **Run anyway**.

No Run anyway button? Then Smart App Control or your organization's rules block unsigned apps on that computer,
so Claves does not open there yet.

### Linux

- Debian, Ubuntu: [`.deb`](https://github.com/VlaKek/claves-releases/releases/latest/download/Claves_Linux.deb), `sudo apt install ./Claves_Linux.deb`
- Fedora: [`.rpm`](https://github.com/VlaKek/claves-releases/releases/latest/download/Claves_Linux.rpm), `sudo dnf install ./Claves_Linux.rpm`
- Arch, Manjaro: [`.pkg.tar.zst`](https://github.com/VlaKek/claves-releases/releases/latest/download/Claves_Linux.pkg.tar.zst), `sudo pacman -U ./Claves_Linux.pkg.tar.zst`
- Any other: [`.AppImage`](https://github.com/VlaKek/claves-releases/releases/latest/download/Claves_Linux.AppImage), `chmod +x Claves_Linux.AppImage`, then run it

Claves saves keys only in a Secret Service (GNOME Keyring or KWallet).

## First steps

1. Press **See the demo**: a shop with made-up data that runs nothing.
2. Open the menu with the project's name, top left. Press **Open a folder…** and pick a project of yours, or
   **New project…** and choose the "Bot" template.
3. In the same menu, open **Agents** and turn on **Propose designs**. In Settings, add an AI provider for the assistant
   or connect your own agent. Then ask for a screen for your project.

**[The user guide](docs/guide.en.md)** goes through all of it, with [a screen for your project, step by step](docs/guide.en.md#a-screen-for-your-project-step-by-step). Connecting Claude Code,
Codex and other agents, their tools and rights: **[Agents](docs/agents.en.md)**.

## Privacy

- No account, no Claves servers, no telemetry. Projects, settings and keys stay on your computer.
- Keys live in the system's own keychain. Claves never shows a saved key again.
- If you use an AI, what it reads goes to its provider. The Privacy section of Settings lists everything that
  leaves your computer.

## License

| Who | Terms |
|---|---|
| Individuals and the self-employed | Free, also for projects you earn money with |
| Companies, businesses with employees and other organizations, also when their staff use Claves in their work | [Extended license from the author](https://github.com/VlaKek/claves-releases/issues/new?template=license.yml) |

The full text: [English](https://github.com/VlaKek/claves-releases/releases/latest/download/LICENSE.txt),
[Russian](https://github.com/VlaKek/claves-releases/releases/latest/download/LICENSE.ru.txt).

## Help

The answer may already be in the [user guide](docs/guide.en.md).
[Report a bug](https://github.com/VlaKek/claves-releases/issues/new?template=bug.yml) or
[suggest an idea](https://github.com/VlaKek/claves-releases/issues/new?template=idea.yml), in English or Russian. Please
report a security problem [privately](https://github.com/VlaKek/claves-releases/security/advisories/new). GitHub asks you
to sign in for each of these.
