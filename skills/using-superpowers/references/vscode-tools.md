# VS Code (Copilot Chat) Tool Mapping

Skills use Claude Code tool names. When you encounter these in a skill, use your VS Code Copilot Chat equivalent:

| Skill references | VS Code Copilot Chat equivalent |
|-----------------|----------------------|
| `AskUserQuestion` / "ask multiple choice questions" / "present options" | `vscode_askQuestions` |
| `Read` (file reading) | `read_file` |
| `Write` (file creation) | `create_file` |
| `Edit` (file editing) | `replace_string_in_file` (or `multi_replace_string_in_file` for several edits) |
| `Bash` (run commands) | `run_in_terminal` |
| `Grep` (search file content) | `grep_search` |
| `Glob` (search files by name) | `file_search` |
| semantic / natural-language code search | `semantic_search` |
| `TodoWrite` (task tracking) | `manage_todo_list` |
| `Skill` tool (invoke a skill) | `read_file` on the skill's `SKILL.md` path, then follow it |
| `WebFetch` | `fetch_webpage` |
| `Task` tool (dispatch subagent) | `runSubagent` (use the `Explore` agent for read-only research) |

## Asking the user — use the native question UI

This is the most common adaptation mistake in VS Code. When a skill tells you to
**ask a clarifying question, ask a multiple-choice question, or present a set of
options** (for example in `brainstorming` or `finishing-a-development-branch`),
call the `vscode_askQuestions` tool. Do **not** render the choices as a numbered
or bulleted list in your text reply — that defeats the native picker and forces
the user to type answers by hand.

- One question per `vscode_askQuestions` call when a skill says "one question at a time" (e.g. `brainstorming`).
- Provide the `options` array for multiple-choice questions so the user can click a choice.
- Mark the skill's recommended choice with `recommended: true` when the skill expresses a recommendation.
- Use a free-text question (omit `options`) only when the skill genuinely wants open-ended input.

Example — `finishing-a-development-branch` "Present Options" step becomes a single
`vscode_askQuestions` call with the four (or three) structured options rather than
a list typed into the chat.

## Visual companion — use the built-in Simple Browser

The `brainstorming` visual companion runs a local server and normally tells the
user to open a `localhost` URL in an external browser. In VS Code, keep the user
in the editor instead:

- Launch the server with `run_in_terminal` in background/async mode so it survives
  across turns, then read `$STATE_DIR/server-info` for the URL.
- Open that URL **inside VS Code** with the built-in Simple Browser by running the
  `simpleBrowser.show` command via `run_vscode_command` (pass the URL as the
  argument). It renders in a webview tab beside the chat, and the companion's
  WebSocket clicks still flow back to `$STATE_DIR/events`.
- If `run_vscode_command` / Simple Browser isn't available, tell the user once to
  run **"Simple Browser: Show"** from the Command Palette and paste the URL.

See `brainstorming/visual-companion.md` for the full loop.

