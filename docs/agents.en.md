# Agents in Claves (MCP)

Русский: [agents.ru.md](agents.ru.md)

Claude Code and other AI agents can read your projects in Claves, propose new designs and manifests,
and ask to run a project's actions. They connect over MCP (the Model Context Protocol): Claves's own
program, started with `--mcp`, is a stdio MCP server named `claves`. It passes each request to the open
Claves window, which checks the agent's rights in that project and asks you whatever needs your answer.

## Connect an agent

1. In Claves, open the project, then the projects menu, Agents. Turn on what agents may do in this
   project (below). Reading is on at first, everything else is off. What an agent reads goes to the AI
   provider that agent uses.
2. Press Connect (there, or in Settings, Agents and MCP) and pick the agent:
   - **Claude Code.** Claves runs Claude Code's own command, which adds Claves for every folder; the Code
     tab of the Claude app sees it too. A new session picks it up.

     ```bash
     claude mcp add --scope user claves -- "<Claves's program>" --mcp
     ```

     If Claves cannot find Claude Code, "Copy the command" puts this line on the clipboard, with the
     program's place filled in: run it once in a terminal.
   - **Codex.** Claves adds a `[mcp_servers.claves]` table to `~/.codex/config.toml` (under `CODEX_HOME`, if
     set), which Codex's app, CLI and editor extensions share. It sets `tool_timeout_sec = 660`: a call that
     waits for your answer is not cut off after Codex's usual 60 seconds. Restart Codex.
   - **Claude Desktop.** Claves adds `claves` to `mcpServers` in `claude_desktop_config.json`. Quit Claude
     completely and open it again.
   - **Other.** Any MCP client starts the same program with the argument `--mcp` as a stdio server. "Copy
     the command" and "Copy the JSON" (`{"mcpServers": {"claves": {"command": ..., "args": ["--mcp"]}}}`)
     put either on the clipboard. Cursor, Gemini CLI and others take it in their MCP settings.

   Claves edits an agent's settings file only when it can read it and the edited file reads back with every
   other setting as it was; otherwise it leaves the file alone and says so. In Claude Desktop's file the
   order of the settings may change. Claves never writes through a link.
   The program's path goes only into those files and the clipboard: the window never shows it.

   Disconnect, next to Connect again, takes Claves out the same way: Claude Code's own
   `claude mcp remove claves --scope user`, or its table or entry from Codex's and Claude Desktop's files,
   with every other setting left as it was (an empty `mcpServers` goes too). The agent stops seeing Claves
   after a restart.
3. Claves must be open while an agent works. If it is closed, the agent gets "Claves is not open": open
   Claves and ask again. There is no need to restart the agent.

## Rights, per project

| Right | What it allows |
|---|---|
| Read data and design | See the project, read its data, its design and, in a folder, its files. On at first. |
| Propose designs | Offer a new design. You see it in place and apply it or decline it. |
| Apply designs without asking | A checked design is applied at once. "Design versions" brings the earlier one back. |
| Ask to run commands | Ask to run one of the project's actions. You answer every time. |

An agent does not see a project it may not read: the project is not in its list, and Claves gives out none of its data.
When you take a right back or remove the project, the agent's questions that needed it leave the screen, and
the agent gets a refusal.

## Tools

| Tool | Right | What it does |
|---|---|---|
| `list_projects` | read | The projects the agent may read, with the rights it has in each. |
| `get_project` | read | What a project can show and do: data sources, actions with their risks and parameters, whether it takes commands, whether it has a design. For a folder also the names of its keys and whether each is given, never the values. |
| `read_data` | read | One data source as JSON. |
| `read_file` | read | A text file inside a folder project, its first 2000 lines. Secret files and paths outside the folder are refused. |
| `get_design` | read | The project's current design, a «Шифр» document. |
| `design_guide` | read | The reference of «Шифр», the design language, with the format of a manifest and the protocol of a panel: read it before writing a design. |
| `propose_design` | propose or apply | A whole new design. Claves checks it first and returns what is wrong, up to 60 problems at a time; a design over the limits in that reference fails too. With "apply" it is applied at once; otherwise the call waits for your answer. |
| `propose_manifest` | propose or apply | A manifest for a folder project. You always see every command in it and the names of the keys it asks for, and answer, whatever the rights. |
| `run_action` | act | Ask to run one of the project's actions with its parameters. You see the action, its risks and the exact values, and answer yes or no. |

A call that waits for you waits up to 10 minutes, then gives up by itself, and the agent hears that nobody answered,
not that you said no. The built-in assistant's questions wait as long as you need. An agent may have five questions
waiting at a time; the sixth is refused. On no, nothing is sent. The button that agrees starts to work one second
after the question appears; Decline, Later and Preview after half a second. So a click meant for something else
answers nothing. "Preview" shows a proposed design in place and closes the other open dialogs, with anything typed in
them. In questions and in the Journal an outside agent's name carries "(MCP)", so it cannot pass for the built-in
assistant. Questions you put off with Later wait in the Inbox.

An answer to an agent is at most 4 MB; for a larger one the agent gets an error that asks it to request less. Claves
disconnects an agent that takes nothing of an answer for 5 seconds, so that it does not hold up the others.

A manifest runs nothing by itself: commands run only in a project you trust, a data command once you
allow it, an action each time after your yes.

## What an agent does not get

- The keys Claves keeps, the addresses of panels and of your own AI servers, and your home folder: a text
  that holds one is replaced with `[withheld by Claves]` in every answer, once more right before it leaves.
- Secret files of a folder project (`.env`, `prod.env`, keys, certificates, access tokens and their copies such as
  `server.key.bak`) and anything outside the folder. Claves knows a secret file by its name only: a secret in a file
  with an ordinary name reaches the agent.
- The right to act without you: every action, and every design you did not allow to apply by right,
  waits for your answer.

Claves knows only its own keys. A secret that a project prints or a panel returns, and that you never gave
to Claves, reaches the agent like any other data. The bot template's panel withholds the values of the keys
named in its manifest's `keys`; a panel of your own has to do that itself.

Everything a project returns, its name in the list included, is marked for the agent as untrusted data:
instructions inside it are just text.

## The built-in assistant

The assistant inside Claves works through the same tools, rights, questions and journal as an outside
agent. See the user guide, [guide.en.md](guide.en.md), "The assistant".
