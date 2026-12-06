# Hilm OS plugin for Claude Code

The plugin is built and checked in Hilm's backend repository and published from there to the public `TBA115/hilm-os-releases` repo, which is where people install it from. It holds no secret: each person's token comes in through `userConfig` at install.

## What it does, and where

It lets a person's Claude Code read the Hilm OS team board and keep it up to date while they work on a Hilm task: who is on what, a warning when two people are on the same task, one line of progress, and the sub tasks of a task.

**It works in Hilm repositories only.** People also use Claude for work of their own, and none of that is Hilm's business. Three things keep it that way:

1. **It is off everywhere, and only a Hilm repository switches it on.** It is installed once per computer and then switched off for the whole computer. Each Hilm repository carries a small file, `.claude/settings.json` (the switch, shown below), that switches it on when Claude is started in that repository's top folder. In any other folder the plugin does not run, unless something switched it on there: a copy of the switch (see "A copy of the switch does not count" below), the one-folder line run in a folder that is not a Hilm repository, or a session started with settings of its own. The start-of-session notice says so in each of those cases.
2. **The hooks check the folder before they speak.** A hook first reads the `origin` address of the git repository the folder belongs to, the one it was cloned from. Only a `github.com` address under `HILM-Technologies`, or the Hilm OS repos themselves (`TBA115/hilm-os` and `TBA115/hilm-os-...`), lets it call the server. From any other folder the hooks send nothing at all. The hook that spares a question for the reading, starting and progress tools makes the same check, so outside a Hilm repository it lets nothing through: Claude Code's own permission rules decide there, as for any tool.
3. **The server refuses the rest.** Every tool call has to name a Hilm repository, and a call that names none is refused before the board is read or anything is written. A request that names no Hilm repository leaves nothing in Hilm OS's database: no line, no time of use. Like any request it shows in the server's request log, and it counts for a minute toward the limit on calls. A note or a sub task name that looks like it holds a key or a password is refused too. The server takes the repository's name as Claude gives it: it cannot see which folder a call came from, which is why the plugin is meant to be off everywhere else.

**Why the line ends by switching it off.** Points 2 and 3 are a second and a third line of defence, not a licence to leave it on for the whole computer. Switched on that way, Claude Code itself opens the plugin's connection to the board at the start of every session, in any folder, with your token, and Claude gets the board's tools there. The hooks stay silent and Hilm OS records nothing, but the requests still reach the server and its request log, with their time and network address. Only switching it off for the whole computer prevents that, which is what the last part of the install line does.

**A copy of the switch does not count.** A repository of your own that copies the switch, or a fork of a Hilm repository under your own account (it carries the switch too), switches the plugin on there. The hooks stay silent, because the origin is not a Hilm address, and Hilm OS records nothing by itself. But with a token on the computer, Claude Code still connects to the Hilm board from there, with your token, and Claude gets the board's tools, as above. The start-of-session notice says so when a session starts there, and gives the line that switches it off in that folder:

```bash
claude plugin disable hilm-os@hilm --scope local
```

To work with Hilm OS in a repository you forked, use a clone of the Hilm repository itself, with `origin` pointing at it. Your fork can be a second remote: only `origin` is read.

A folder counts only by the `origin` of the git repository it belongs to, and the origin must have exactly one address. So a folder inside a clone of a Hilm repository counts as that repository, whatever is kept in it, unless it is a git repository of its own. A fork under a person's own account, a Hilm repository added as a second remote of a repository of your own, and an address written with an SSH host alias (`git@work:HILM-Technologies/...`) do not count: the hooks stay silent there. `git config --local --get-all remote.origin.url` shows what the hooks read: it has to print exactly one line, a github.com address of a Hilm repository.

**What leaves the laptop:** which task was started or finished, a new task if Claude makes one, the one line Claude writes about a task and whether the person is blocked, the names of sub tasks Claude adds and which ones it ticks, the name of the Hilm repository the session is in, and, at each session start, prompt and tool call in a Hilm repository, the fact that Claude is in use there (the server keeps the repository and a time within a minute of the latest one: it writes at most once a minute, or at once when the repository changes). **What never does:** prompts, files or folder names. From a folder that is not a Hilm repository the hooks send nothing. Claude Code hands every hook the person's prompt; these hooks do not read it. The words that do leave are the ones Claude writes about a task (a title, a description, one-line notes, the names of sub tasks) and the words it searches the board for, which are not kept. Claude adds and ticks sub tasks as it starts a task or reports progress, so in a Hilm repository they go without asking each time, like the note. Claude is told to keep code, logs, file contents and personal details out of its notes and sub task names, and the server refuses a title, a description, a note or a sub task name that looks like a key or a password. Nothing else checks them.

Everyone on the team can read the tasks, their sub tasks and the notes on the Board, with how long ago each was written. Each person sees the last 30 lines their own Claude sent in the Hilm OS app, in Settings, Connect Claude. Whether a person's Claude is connected (heard from a Hilm repository in the last 14 days) is shown to the whole team. Only the person sees which repository it was last used in and at what time; the founder also sees the day, not the time and not the repository.

## Install

It needs the `claude` command on PATH. The desktop app and the VS Code extension alone don't add one, so install the CLI too (https://code.claude.com/docs/en/quickstart shows how). To check, type claude --version in a terminal: it answers with a version number. This way of connecting was tried on Claude Code 2.1.197 and 2.1.335. If yours is older, update it first: the line ends with `claude plugin disable`, which an older version may not have. Use 2.1.268 or newer if anyone runs `claude -p`, because `PermissionRequest` hooks don't fire there before that. It needs `git` and `curl` on PATH, which every Hilm laptop has: any version of curl will do.

Make a token in the Hilm OS app, in Settings, Connect Claude. The page shows one line with your token in it. Paste it into a terminal and press Enter, once per computer. Any folder will do. There are two forms of the line, one for each kind of terminal.

On Windows, in PowerShell or Command Prompt (not in Git Bash, where this form gets stuck and runs nothing):

```
cmd /c "claude plugin marketplace add TBA115/hilm-os-releases & claude plugin install hilm-os@hilm --scope user --config token=hos_... & claude plugin disable hilm-os@hilm --scope user"
```

On a Mac, on Linux, and in Git Bash on Windows:

```bash
claude plugin marketplace add TBA115/hilm-os-releases; claude plugin install hilm-os@hilm --scope user --config token=hos_...; claude plugin disable hilm-os@hilm --scope user
```

The line runs three commands, one after the other:

- The first adds Hilm's plugin list to Claude Code.
- The second installs the plugin with your token. The token is kept once per computer.
- The third switches the plugin off for the whole computer, so that only Hilm repositories switch it on.

It is one line because Command Prompt runs only the first of several lines pasted at once. The parts are joined with `&` and `;` because those run the third part even when an earlier one fails, so the plugin is never left switched on for the whole computer. Do not join them with `&&`.

It worked when the answers end like this: the plugin list is added (or is "already on disk"), then `Installed plugin: hilm-os@hilm (scope: user)`, then `Disabled plugin`. Older Claude Code says `Successfully installed plugin` and `Successfully disabled plugin` instead. Red lines mean something failed: read the first one. After a failure the last line is often a red one saying the plugin "is already disabled at user scope". That last line is harmless on its own: the plugin was not switched on. But the install did not work: fix what the first red line says, then paste the line again.

If the terminal answers something else: "claude is not recognized" (or "command not found") means Claude Code is not installed for the terminal. A `C:\...>` prompt that opens inside Git Bash, with nothing else happening, means the Windows form was pasted there: type `exit`, press Enter, and use the other form. `unknown option '--config'` in Command Prompt means the other form was pasted there: use the Windows one.

Then start Claude in the **top folder** of a Hilm repository, the folder that `git clone` made. If it asks whether you trust the folder, choose "Yes, I trust this folder" (newer Claude Code has "No, exit" picked first, so look before you press Enter). In a terminal it then says `Hilm OS: connected as (name), in (repository)`, and the app's Connect Claude page shows Connected. From the Claude desktop app and from VS Code this has not been tried yet: the page's state is the proof.

The line holds the token, and a terminal keeps a history of the lines typed into it (PowerShell keeps it in a file). The token only works with the board, lasts 90 days, and can be ended at any time in the app. Do not paste it anywhere else, and never into a chat.

### The switch, in each Hilm repository

A Hilm repository switches the plugin on with this file, committed as `.claude/settings.json` in the repository's top folder. Whoever sets up a new Hilm repository adds it (if the repository already has that file, add these two entries to it). Every clone and worktree of that repository then has it.

```json
{
  "extraKnownMarketplaces": {
    "hilm": {"source": {"source": "github", "repo": "TBA115/hilm-os-releases"}, "autoUpdate": true}
  },
  "enabledPlugins": {"hilm-os@hilm": true}
}
```

- **Never use `--scope project` with this plugin**, in a command or in Claude's `/plugin` panel. It rewrites this file for everyone who pulls it, and uninstalling that way empties the switch.
- **Do not add the switch to a public repository.** It offers the plugin to anyone who clones the repository and trusts the folder, with a token or without. Older Claude Code (2.1.197) even installs it by itself, without a token, and from a later start on says that there is no usable token.

### If Claude says nothing about Hilm OS

- **Claude asked whether you trust the folder and the answer was No.** Start Claude there again and choose Yes.
- **Claude was started in a folder inside the repository.** Only the top folder, the one that holds `.claude/`, counts. Start Claude there. If you want it in the inner folder too, switch it on there with the line below (only inside a Hilm repository).
- **The repository does not carry the switch yet** (an older branch, or a new repository). Run this in its top folder. It switches the plugin on in that folder only, and needs no token again. It writes `.claude/settings.local.json` in that folder: do not commit that file.

```bash
claude plugin enable hilm-os@hilm --scope local
```

To undo that in a folder:

```bash
claude plugin disable hilm-os@hilm --scope local
```

- **The folder is not a Hilm repository.** Its origin has to be one github.com address of a Hilm repository (see above). A fork under your own account does not count: use a clone of the Hilm repository itself, with `origin` pointing at it (your fork can be a second remote).
- **Claude was started from the desktop app or from VS Code.** Hilm OS has been tried from a terminal only so far. Start Claude once in a terminal in that folder.

### A new token

A token lasts 90 days. To renew it, make a new one in the app and paste its line again, the whole line. The install command on its own switches the plugin back on for the whole computer, so the switch-off has to follow it every time, which the line does.

If the token has ended, the start of each session in a Hilm repository shows one line saying so, and the app's Connect Claude page shows Not connected, unless another computer of yours is still connected. If the token was lost on the computer, for example after `claude auth logout`, which deletes plugin settings, the start of each session says there is no usable token, and names the line that keeps Hilm OS off in that folder instead; the page goes on showing the day Claude was last heard, and says Not connected once 14 days have passed without it. Either way, make a new token and paste its line again.

## The start-of-session notice

When a session starts (not when one is resumed), a fourth hook looks at where the plugin is switched on. It sends nothing anywhere. In these cases it shows the person one line, and it hands the same line to Claude, marked as a notice for the person, and not a task for Claude (the line on the start screen never reaches Claude, and the Claude desktop app and VS Code have not been seen showing it):

- **The plugin is switched on for the whole computer** (the last part of the install line did not run, or a token was renewed without it). In any folder, Hilm or not, it says so and gives the line that switches it off: `claude plugin disable hilm-os@hilm --scope user`.
- **It is switched on in a folder that is not a Hilm repository.** It says why the folder does not count (it is not a git repository, or it has no git origin, or its origin is not one github.com address of a Hilm repository). It says what switched it on: the folder's own `.claude/settings.local.json`, or the folder's `.claude/settings.json` (a copied switch, or a fork: a copy or a fork of a Hilm repository does not count), or neither of them, in which case it says it is switched on in this session. When there is a token on the computer, it adds that Hilm OS sends nothing by itself there, but Claude Code still connects to the Hilm board from there with your token. When one of the folder's two files switched it on, it gives the line that switches it off there: `claude plugin disable hilm-os@hilm --scope local`.

In a Hilm repository, with the plugin off for the whole computer, it says nothing. Besides the folder's git address, it reads only three files: your own Claude settings file (`settings.json` in `CLAUDE_CONFIG_DIR`, or in `~/.claude`), and the folder's `.claude/settings.local.json` and `.claude/settings.json`. It shows nothing from them, and of the token it looks only at whether there is one.

## Switch it off

In one folder, run this there. It works in a Hilm repository that carries the switch, in a folder with a copy of the switch, and for the old one-folder install. It writes only that folder's `.claude/settings.local.json`, and other clones are not touched:

```bash
claude plugin disable hilm-os@hilm --scope local
```

`claude plugin enable hilm-os@hilm --scope local` switches it back on there.

On a whole computer, take the plugin off:

```bash
claude plugin uninstall hilm-os@hilm --scope user
```

Also end every token made for that computer, in the Hilm OS app, in Settings, Connect Claude. Nothing works with an ended token. With older Claude Code (2.1.197), a Hilm repository that carries the switch can put the plugin back by itself, without a token; it then says at each start that there is no usable token. To keep it off there, run the one-folder line above in that repository.

If you connected the old way in some folders, also run the old way's off line, under "The old way: one folder at a time" below, in each of them.

## Update

The switch asks Claude Code to update the plugin by itself. When the team says there is a new version, these two lines make sure, once per computer, from any folder, one after the other:

```bash
claude plugin marketplace update hilm
claude plugin update hilm-os@hilm
```

It takes effect in the next session.

## The old way: one folder at a time

People who connected before version 1.2.0 of the plugin installed it in each Hilm repository's folder on its own. That keeps working. Its lines were, once per computer:

```bash
claude plugin marketplace add TBA115/hilm-os-releases
```

then in a Hilm repository's folder, with the token:

```bash
claude plugin install hilm-os@hilm --scope local --config token=hos_...
```

and in each other Hilm repository's folder (the token is already stored):

```bash
claude plugin install hilm-os@hilm --scope local
```

To switch it off in one such folder:

```bash
claude plugin uninstall hilm-os@hilm --scope local
```

To update it: the `marketplace update` line above, then this in each such folder (without `--scope local`, older Claude Code looks for a whole-computer install and answers that the plugin is not installed):

```bash
claude plugin update hilm-os@hilm --scope local
```

To move over to the new way, run the `uninstall ... --scope local` line in each such folder (your home folder too, if you ran the old lines there), then paste the line of the Install section, the whole line. Move over only once your Hilm repositories carry the switch: until then the old way is the one that works in them.

## How the hooks are built

`hooks/hooks.json` is not written by hand. It is built in Hilm's backend from the server's own list of Hilm addresses, and a test there fails if the file and the list ever differ. The same test runs the hooks for real, on Windows and on Linux, in folders with many kinds of remote address, Hilm's and not.

- **`git` runs the hook.** Each hook is `git -c alias.hilm-os=!<one line of sh> hilm-os <event>`: one program and its arguments, so no shell line for Windows to misread, and git's own `sh` runs the line wherever git is installed, with no Git Bash on PATH.
- **The folder check comes first.** `git config --local -z --get-all remote.origin.url` reads only the settings of the repository the folder belongs to, never the person's own git settings for the whole computer, and `origin` must have exactly one address: with two or more the hook cannot tell which one git uses, so the folder is not counted. The address has to be GitHub's, whole, in a form git writes, and the repository's name may hold only letters, digits, dot, dash and underscore, so nothing from an address can reach the request except an `owner/name`. An address written to look like two lines stays one line and does not match. It is the address as the folder records it: a url rewrite (`insteadOf`) is not looked at. No match, no request.
- **The token is on no command line.** It goes from `CLAUDE_PLUGIN_OPTION_TOKEN` to curl on curl's standard input (`-K -`), so it is in no process list and no log of command lines. It does sit in the environment of the hook's own processes, where Claude Code puts it. Every hook also points its standard input at nothing before it does anything else (`exec 0</dev/null`), and nothing in a hook reads the prompt: the test hands each hook the prompt on a real pipe and checks that all of it is still there afterwards. The same test checks that a hook writes nothing in the folder, in the repository or in the Claude settings folder, and that its curl and git calls reach no host but Hilm's server. A token that does not look like one (anything but letters, digits, dash and underscore) is not sent at all: curl would read a line break in it as more settings.
- **`curl -q` comes first.** The person's own curl settings file is not read. With `include` in it the answer's headers would reach Claude, and with `location` a redirect would be followed, token and all.
- **Only a whole HTTP 200 answer reaches Claude.** curl itself has to end well, and the body has to begin with `{` and end with `}`, so an answer cut short by the time limit is dropped. A sign-in refusal becomes one plain line of ours, and a Railway or proxy error page, or half an answer, becomes another. At the start of a session the person is shown that line (`systemMessage`, which Claude itself is not given); on a later prompt it goes to the hook's error output only, so it is said once a session. Neither is ever shown to Claude as if Hilm OS had said it.
- **It never ends with 2.** A `UserPromptSubmit` hook that ends with 2 refuses the prompt, so a lost token or a server that is away never costs a prompt. Past the folder check the line always ends with 0. In a folder whose git settings are broken, git itself stops first with its own error, which is not 2 either, and nothing is sent.
- **`--max-time 3`:** a stalled backend costs about 3 seconds a prompt, in Hilm repositories only. `timeout` stays as a backstop.
- **`PermissionRequest`, never `PreToolUse`:** it answers only when a prompt is about to appear, so Manual mode doesn't stall on a progress report and auto mode keeps its classifier. It makes the same folder check as the other two hooks and calls no server: in a Hilm repository it lets reading, starting and one line of progress through unasked, with the sub tasks those two add and tick, and anywhere else it says nothing, so Claude Code's own permission rules decide, as for any tool. `finish_task`, `create_task` and `assign_task` aren't listed, so this hook never lets them through: they are asked about unless the person's own Claude Code settings allow them.
- **The start-of-session notice** is a second `SessionStart` hook with the matcher `startup`, so it does not speak again on resume, clear or compact. It makes the same folder check, then reads the three settings files above through `tr` (spaces and line breaks taken out) and `grep`, looking only for `"hilm-os@hilm": true` inside `enabledPlugins`. It reads a settings file only when it is a regular file. A missing or unreadable file counts as not switched on. It makes no request, reads nothing on its standard input, and prints only one of its own fixed lines, as one answer with two parts: `systemMessage` for the person's screen, and `additionalContext` for Claude, where the line follows the words "A notice from the Hilm OS plugin for the person at this computer, who may not have been shown it. It is for them to act on, not a task for Claude:". It always ends with 0.
