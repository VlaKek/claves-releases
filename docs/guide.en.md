# Claves: the user guide

Русский: [guide.ru.md](guide.ru.md)

Claves is a desktop app for your projects: bots, sites, scripts, any folder or repository. It shows a
project's data on screens of its own and runs the project's commands when you say yes. You can ask an AI
for a new interface for a project. Claves checks it before showing it and keeps the earlier ones, so you can
go back. The work itself stays in the project.

- No account and no Claves servers. Projects, interfaces, settings and keys stay on your computer.
- Bring your own AI: you connect a provider with your own key and pay it directly. Claves works without one.
- No telemetry. By itself Claves asks only your own panels for their data and GitHub for a new version, when it
  starts and then once a day. You can turn the version check off.
- Free for individuals. Companies and other organizations need an extended license, also when their staff use Claves in
  their work: [contact the author](https://github.com/VlaKek/claves-releases/issues). The terms are in Settings, About.

On this page: [Install](#install), [First start](#first-start),
[A screen for your project, step by step](#a-screen-for-your-project-step-by-step), [Settings](#settings),
[Projects](#projects), [The look and its history](#the-look-and-its-history), [The assistant](#the-assistant),
[Agents (MCP)](#agents-mcp), [Inbox and Journal](#inbox-and-journal), [Updates](#updates), [Your data](#your-data),
[Uninstall](#uninstall).

## Install

Download the file for your system from the latest release on the
[releases page](https://github.com/VlaKek/claves-releases/releases).

Claves is not signed by Apple or Microsoft yet, so each system warns you the first time.

### macOS 13.3 or newer (Apple Silicon and Intel)

1. Open `Claves_macOS.dmg` and drag Claves to Applications.
2. Open Claves. macOS says it cannot check the developer: press Done.
3. Open System Settings, then Privacy & Security. Near the bottom it says Claves was blocked: press
   Open Anyway and confirm with your password or Touch ID. From then on Claves opens normally.

### Windows 10 and 11

1. Run `Claves_Windows-setup.exe`. It installs Claves for your user only, without administrator rights.
2. If SmartScreen says "Windows protected your PC", press More info, then Run anyway.

### Linux (x86-64)

- Debian, Ubuntu and similar: the `.deb` file, `sudo apt install ./<file>.deb`
- Fedora and similar: the `.rpm` file, `sudo dnf install ./<file>.rpm`
- Arch Linux, Manjaro and similar: the `.pkg.tar.zst` file, `sudo pacman -U ./<file>.pkg.tar.zst`
- Any other: the `.AppImage` file. Make it executable (`chmod +x <file>.AppImage`) and run it.

Claves keeps keys in the system keychain, on Linux the Secret Service (GNOME Keyring or KWallet). Without one
Claves saves no keys and never writes them as plain text. Install one, then add the keys again.
Settings, Saved keys lists every saved key: whose it is and whether the system gave it to Claves, without the key itself.
After Claves updates, macOS may ask whether it can have a key: press "Always Allow". If access was not given, "Check
access" in the same place makes macOS ask again. Copy puts the key on the clipboard without showing it; after a minute,
or when you quit, Claves clears it, unless you copied something else. It does not go to your iPhone or other Apple
devices over Universal Clipboard.

## First start

With no project yet, Claves shows its start screen, with the ways to start on the right:

- **Open a folder…**: any folder or repository on this computer.
- **See the demo**: a shop with made-up orders, sales and stock. It runs nothing and shows what a project looks
  like in Claves.
- **New project**: a folder made from a template, "Bot" (runs on a schedule, has a test mode and a status
  screen; needs Python 3) or "Empty project".
- **Connect a panel**: a project that serves its own panel, on this computer or on your server.
- **Project from a file**: an interface saved by Claves on another computer.
- **AI provider**: only the built-in assistant needs one. Connect it now or later.

The language switch (English, Русский) is on the left, next to the "How it works" and "Settings" buttons.

On the first start a tour opens: three short steps on how Claves works. You can see it again
at any time: "How it works" on the start screen, the "?" button at the bottom of the sidebar, or Settings,
General.

Claves opens once: a second start brings the open window forward.

## A screen for your project, step by step

The demo shows how a finished project looks. This is the way to a screen of your own:

1. Open the projects menu (top left) and press **Open a folder…**. Pick a project of yours. Claves shows its README
   and files, and runs nothing.
2. In the same menu open **Agents** and turn on **Propose designs**.
3. Choose who draws: the assistant inside Claves needs an AI provider (Settings, AI providers), your own Claude Code or
   Codex needs only a connection (Settings, Agents and MCP, Connect).
4. Say what you want to see, in plain words. For example: "Show the last ten runs of this bot, what it spent this
   week, and a button that runs it now." To the assistant write it under **Assistant**, top right. To your own agent
   write it where you always do, and name the project and Claves.
5. If the project has no manifest yet, the agent proposes one: the files the screen reads and the commands it may run.
   Read them, then press **Write the manifest**. Nothing runs from that.
6. Next comes the design. **Preview** shows it in place, **Apply** keeps it, **Decline** drops it.
7. If the screen needs commands, open **Folder and trust** in the projects menu, read the commands and press **Trust**.
   Then press **Allow and run** on the screen.
8. Something is not right? Say what to change. "Design versions" in the projects menu brings back any earlier look.

<img src="https://github.com/VlaKek/claves-releases/raw/main/images/agent.en.png" width="720" alt="A question about a new design that Claude Code proposes for a project">

## Settings

The Settings button at the bottom of the sidebar, ⌘ , on macOS or Ctrl + , on Windows and Linux. It holds
everything about Claves itself; agents' rights, the folder, trust and the schedule stay in their
project's menu.

- **General**: language, the tour, keyboard shortcuts.
- **Appearance**: the theme, Silence (the default), Brass, Steel, Moss, the light Paper and Frost, and
  Contrast for low vision. "Follow the system" switches between a day and a night theme with the system's
  light and dark mode. Also the accent (the colour of buttons and focus), scale, font, "A project's
  colours" (a project with a design of its own colours its part of the window, or, if you like, the whole
  window) and "Motion". Full motion answers what you do: a button sinks under a press, a menu grows out of
  its button, the highlight moves between items. Calm keeps only the fades, and Claves goes calm by itself
  when the system asks for less motion. None turns it all off. Nothing in Claves moves by itself.
  When macOS asks for less transparency, menus and dialogs become solid.
- **Agents and MCP**, **AI providers**, **Python and Node**, **Updates**: as described below.
- **Privacy**: what leaves this computer, and when, in one list.
- **About**: the version and build, the rights holder, the license of Claves, how to report a
  vulnerability, and the tour.

On the keyboard, Tab moves from one control to the next. Arrows move between accents, templates and the rows of a
list, and scroll a long panel that Tab has reached.

## Projects

The projects menu (top left, the project's name) switches projects and holds everything else about the
open one.

### A question before a command

Claves asks you before each action. The question shows the project's own title for the action, its risks, the values
it sends and, for a folder, the exact command, whatever words a design puts above them. Characters nobody can see, or
that turn the text around them, show as codes such as `\u{202e}`. If the question is longer than the window, it
scrolls, and its buttons stay in view. The button always says "Go ahead": a design cannot give it another word.

An open question stays until you answer it; another one does not take its place. A click on "Go ahead" in the first
half second after the question appears does nothing, and neither does the second click of a double click that began
before it. "Cancel" and the keyboard work at once. When an agent or a custom block asks, the button that agrees
starts to work after a second. If Claves has to ask for a project's key, or you press "Preview" in an agent's
question, the other open dialogs close, and what you typed in them is lost.

After your yes the question closes and a note stays while the command runs. When a command fails, its note stays
until you close it. "No answer came" means the command may have run: check before you repeat it.

Quitting Claves stops the commands it runs on this computer, without asking, and the Journal says so. A command on a
server goes on there, and so does a scheduled run that has begun.

### A folder on this computer

Claves answers for a folder itself, from two files in it:

- `.claves/manifest.json`: what data the project has (files it reads, commands it runs), its actions,
  tasks on a schedule and the names of the keys it needs;
- `.claves/design.json`: how it looks, in the «Шифр» design language. An agent reads its reference from Claves itself, with
  `design_guide`.

A folder without them shows a simple view: its README, files and git. The assistant ("Ask the assistant") or an
agent can propose a manifest and a design; you see every command before the manifest is written.

**Trust.** Until you trust a folder, Claves runs nothing in it, not even git. "Folder and trust" lists
every command exactly as it would run. After Trust, a data command runs once you allow it, and an action
runs each time after a question that shows its exact command. When a command changes, Claves asks again.

"Stop trusting" stops the project's commands that run at that moment, a scheduled run included, takes its tasks off
the schedule and forgets the commands you allowed. If you trust the folder again later, you allow the commands and turn
the tasks on again.

**Keys.** If the manifest names keys (a channel token, an API key), "Folder and trust" has a Keys part.
Paste a value and press Save: Claves keeps it in the system keychain and gives it to the project's commands as an
environment variable. Claves does not show it again and withholds output that contains it, from the window, agents,
the Journal and logs. A key shorter than 8 characters, or one written another way, in base64 for example, it does not
recognise. If the system does not give Claves a saved key,
the project's commands do not start, and Claves says why.

**Schedule.** Tasks from the manifest, each with a switch. A task you turn on runs from the system's own scheduler
(launchd on macOS, Task Scheduler on Windows, systemd on Linux), also while Claves is closed, as long as you are signed
in. Each run goes through Claves: it checks trust and the command, passes the keys and writes the run to the Journal. A
task that fails shows up in the Inbox. If you move Claves to another place, turn the tasks on again. If a task was
turned off or deleted outside Claves, the Schedule says that the system does not run it: turn it on again or press
"Remove". When the command or the times in the manifest change, the task shows as changed, and "Update" puts the new
ones in after you see them. "Remove" also takes out a task the manifest no longer has.

- On macOS turning a task off or updating it also stops a run in progress. On Linux and Windows that run goes on to its end; to
  stop it at once, press "Stop trusting".
- "Every … min" counts only while the computer is awake and you are signed in. On macOS a run that falls into sleep is
  skipped, and on macOS and Linux the count starts over at each sign-in. For a daily task use a time of day (`at` in
  the manifest).
- A time of day missed while the computer slept runs when it wakes. A time missed while the computer was off runs later
  on Windows and Linux, and not at all on macOS.
- On Linux tasks stop when you sign out. To keep them running, enter `loginctl enable-linger` in a terminal once.

**Python and Node.** Commands run with the programs on this computer. If Python or Node is missing,
Settings, Python and Node, installs Claves's own copy: the official build, checked against its
published SHA-256, kept in Claves's data folder. Nothing else on the computer changes. Removing it brings
back the computer's own.

### A panel

A project can serve its own panel, an HTTP address that describes the project (`/api/claves`) and gives
its data and actions. The protocol is in the reference that agents read with `design_guide`, and `panel.py` of the
"Bot" template is a working example. "Connect a panel" asks for its address and
its key. A key goes over plain http only to this computer; to any other address, only over https.
Change the address and the key has to be entered again: the old one never goes to a new address. A panel
on your own server must be served over https, for example through `tailscale serve`.

If something other than a Claves panel answers at the address, or the panel does not take the key, the project is not
added. A panel that does not answer now is saved, and its data appears once it does. When a panel stops accepting a
key saved earlier, or the system does not give Claves the key, "Sign in with the key" says which of the two it is.

A command on a server may take up to an hour. With nginx in front of the panel, raise its limit too, or it cuts the
command off after a minute: `proxy_read_timeout 1h;`.

A bot from the "Bot" template has its own panel for a server, the file `panel.py`. Claves does not update a project's
files, so a bot made earlier keeps its old one. To take the new one, make a bot from the template in the new version and
copy its `panel.py` and `test_bot.py` over the old ones.

### Save to a file and back

For a folder project, the projects menu has "Save to a file": the project's name and interface (its
manifest and design) in one file. The file holds no keys, addresses, folders or rights; anything in it that
names this computer is replaced with `[withheld by Claves]`. "Project from a file" writes such an interface
into an empty folder you choose. The new project starts untrusted, with agents only reading, and with no
key values: you trust it and give the keys their values yourself. A panel keeps its interface on its own
server and is not saved to a file: connect the same address on the other computer.

### Removing a project

"Remove from Claves" is in "Folder and trust"; a panel has "Remove project" in "Connection". Turn off the project's
scheduled tasks first, or Claves will not remove it. Claves then forgets the project, its rights and keys, and deletes
the design versions, the assistant's conversation and the list of hidden Inbox lines it kept for it. The files on disk
stay, and a project with a panel goes on working. The Journal keeps its lines.

## The look and its history

A project's screens and look live in the project, in `.claves/design.json`. Claves checks the file before
it shows it and keeps the last 30 designs that passed: "Design versions" in the projects menu shows them and
restores one. For a folder project the last 20 also stay in the project itself, in `.claves/history`. A design may
hold custom blocks, small pages written by an agent; they run in a closed frame without network, files or keys. On Windows they need WebView2 152 or
newer, which Windows updates by itself.

If a screen has an error or takes too long to draw, a message stands in its place and the rest of Claves works on. You
can restore an earlier design in "Design versions".

The item you read, the chosen tab and unsaved settings stay in place when the data refreshes or you open another
screen, until Claves closes.

## The assistant

1. Settings, AI providers, "Manage providers", "Add a provider": Anthropic, OpenAI, Google Gemini, OpenRouter,
   Ollama on this computer, or another address that speaks the OpenAI API. Pick a model (its price per million
   tokens is next to it, with a second price if long requests cost more), paste your key into the API key field and
   set a daily limit. A link under the field opens the page where the provider makes keys. The key goes to the system
   keychain and never comes back to the screen. Ollama and other addresses may need no key. Later a click on the
   provider in Settings opens its form.
   - A Claude subscription does not replace the key. The Max, Ultra and Team plans include a monthly amount for the
     API. Turn it on at claude.ai under Billing, in Settings or, for Team, in Organization settings. Create the key in
     the Console organization you link there.
   - For Ollama enter the context set in Ollama itself, by default often less than the model can take. The assistant
     needs at least 64,000: set it in Ollama's settings or with `OLLAMA_CONTEXT_LENGTH`.
2. The Assistant button at the top right opens a conversation about the open project. It may do what
   agents may do in this project (Agents in the projects menu): to let it change the design, turn on
   "Propose designs". A new design waits for your Apply, a command for your yes, as long as you need; a question you
   put off with Later comes back with the Answer button in the conversation. The assistant knows which screen is open,
   so "this screen" is enough.
3. Limits: per project in Agents ($1 a day at first), per provider in AI providers ($2 a day at first).
   Before each request Claves sets the most it can cost aside from both limits, so several conversations at once
   cannot pass a limit together. The answer is then counted at its real price, from its tokens and the prices Claves
   knows, and written to the Journal. If an answer did not arrive whole, or a server on the way gave up waiting for it
   (HTTP 504 or 524), the highest price stays counted, since the provider may charge for it. When even a short answer
   does not fit, the request does not go out, and the assistant says which limit ran short.

"New conversation" starts over. A long conversation costs more, because all of it goes out with every message. Claude,
OpenAI and Gemini charge less for the part they have just read, when the next message follows within minutes, and
Claves counts it at that price. Of a large file or answer of a project the assistant reads the first 40,000 characters.
"Stop" works at once; only a command or a read from the project already under way is waited for. The provider still
charges for an answer it had begun, and the money for it stays aside until it is done. After a stop or an error, "Try
again" or "Go on" continues from the same place. The menu beside the word Assistant changes the model or the provider,
also in the middle of a conversation; a model chosen there is the provider's model in every project.

The provider receives your messages and the project data the assistant reads. Keys that Claves keeps, panel addresses
and the path to your home folder never go out: a message or a piece of data that holds one is replaced as a whole with
`[withheld by Claves]`. So take the path to your home folder out of an error text you paste. Links in an answer show
their address and do not open.

A conversation, with the data the assistant has read, is kept on this computer until "New conversation" or until you
remove the project. In this copy, messages and data with a key, a panel address or the path to your home folder are
replaced in the same way. A conversation longer than a million characters, or one there is no room for, lasts only until Claves closes, and Claves
says so. A message you have not sent lasts as long. A question still open when Claves closes is dropped: "Go on" asks
for it again, which costs a new answer.

From OpenAI the list has only GPT-6 Luna: GPT-6.3 Astra calls tools through another API, which Claves does not speak.

## Agents (MCP)

Claude Code and other AI agents can work with your projects through Claves over MCP. To connect one, open
Settings, Agents and MCP, press Connect and pick Claude Code, Codex, Claude Desktop or another client;
Disconnect there takes it out again. Reading is on at first in every project, and what an agent reads goes to that
agent's own AI provider. How each one is connected, what an agent may do and what it does not get is in
[agents.en.md](agents.en.md).

## Inbox and Journal

Both are screens of Claves's own, at the top of the sidebar.

- **Inbox** (with a number): everything that waits for you, from all projects in one list. Questions from agents and
  the assistant you put off with Later; items that need your approval; failures and stops at a limit in the last day,
  also of the schedule on a bot's server; a panel that does not answer. What such a panel listed before stays in the
  list, but its buttons do not work until it answers.
- **Journal**: a table of who did what (you, an agent, the assistant, the schedule or Claves itself), in which
  project, when, and how it ended. Your decisions are there too: trust, allowed commands, agents' rights, tasks turned
  on or off, keys saved or removed (only the key's name). Each line keeps the name the project had then, also after you
  rename or remove it. "Stopped before it ended" means that something cut the command off: Claves was closed, for
  example, or you took trust back, removed the project or turned its task off. The screen shows the newest 200 lines;
  the file on this computer keeps at least the last 2,000.

## Updates

When it starts and then once a day, Claves asks GitHub whether a new version is out. The request carries nothing
about you or your projects; GitHub sees your IP address, as with any download. A new version shows up as a message
with "Install and restart": the update is downloaded, its signature checked, and Claves starts again in the new
version. While a command runs, the update does not install: wait for the command to end. An update that is not signed
with Claves's key, or not for the very version announced, is refused. In Settings, Updates, you can turn the check off
or check right away.

On Linux, the AppImage updates itself; a .deb, .rpm or .pkg.tar.zst installation asks for your password to
install the new package. On macOS, Claves is not signed by Apple yet, so after an update macOS may ask whether
Claves may use its keys in the Keychain. Answer only in macOS's own window: "Always Allow" stops the
question for this version. After "Deny" the commands of a project with a saved key do not start. Quit Claves,
open it again and allow access, or paste the key again.

## Your data

Claves keeps its list of projects, the journal, the demo and its own Python and Node in its data folder:

- macOS: `~/Library/Application Support/dev.claves.desktop`
- Windows: `%APPDATA%\dev.claves.desktop`
- Linux: `~/.local/share/dev.claves.desktop`

Keys are in the system keychain, under `dev.claves.desktop`. A folder project's manifest, design
and their history (`.claves/history`) are in the project's own folder.

To start over, turn off every task in each project's Schedule first: the tasks live in the system's scheduler, and
without the list of projects Claves can neither show nor remove them. Then quit Claves and move the data folder away.
On macOS and Windows the look, the language, the design versions, the Inbox lines you hid and the mark that you have
seen the tour stay: Claves keeps them in its window's own storage, outside this folder.

If the list of projects is ever damaged, Claves starts with an empty one and keeps the old file in the data folder; it
never writes over a list it could not read.

## Uninstall

- macOS: move Claves from Applications to the Bin.
- Windows: Settings, Apps, Claves, Uninstall.
- Linux: `sudo apt remove claves`, `sudo dnf remove claves`, `sudo pacman -R claves`, or delete the AppImage.

Turn off a project's scheduled tasks before you uninstall: the system would keep calling Claves. The data
folder and the keys stay until you delete them.
