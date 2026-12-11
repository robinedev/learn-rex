# Rex, from the ground up

Learn the Rex terminal one small step at a time, so you understand what each command does instead of copying it and hoping. By the end you'll have one tidy workspace per project, a layout you can rebuild in seconds, and a few habits that keep your AI assistant from chewing through tokens on work you can do yourself.

This tutorial is written for people who are new to programming. Every lesson follows the same shape (what you'll learn, why it matters, the steps, and a quick check), so you always know where you are and what comes next. It's also meant to keep growing, so if you spot something missing, [jump in and add it](#help-this-tutorial-grow).

**Rex version used:** 1.0.1 on macOS. Commands come from the [official Rex docs](https://www.superlogical.com/rex/docs) and from `rex --help`.

## Contents

- [What Rex is](#what-rex-is)
- [The mental model](#the-mental-model)
- [Before you start](#before-you-start)
- [Lesson 1: one session per project](#lesson-1-one-session-per-project)
- [Lesson 2: tabs and panes](#lesson-2-tabs-and-panes)
- [Lesson 3: running programs](#lesson-3-running-programs)
- [Lesson 4: finding your way around](#lesson-4-finding-your-way-around)
- [Lesson 5: your config file](#lesson-5-your-config-file)
- [Lesson 6: working with an AI assistant](#lesson-6-working-with-an-ai-assistant)
- [How Rex speeds up your day](#how-rex-speeds-up-your-day)
- [How Rex saves AI tokens](#how-rex-saves-ai-tokens)
- [A daily routine](#a-daily-routine)
- [Troubleshooting](#troubleshooting)
- [Cheat sheet](#cheat-sheet)
- [Practice exercises](#practice-exercises)
- [Help this tutorial grow](#help-this-tutorial-grow)

## What Rex is

Rex is a terminal app with a built-in organizer, so all the windows you'd normally juggle for a project live in one named workspace that keeps running even after you close the app. If you've ever lost track of which window had your server in it, or reopened your laptop to find everything gone, that's the problem Rex is built to fix.

It helps with three everyday headaches:

| Headache | What Rex does about it |
| --- | --- |
| Too many terminal windows | Groups your editor, server, tests, and git into one workspace with tabs and side-by-side panes |
| Losing work when you close things | Keeps programs running on the Rex server, so reopening the app puts you back where you left off |
| Setting up the same layout over and over | Gives every action a `rex` command, so a script (or an assistant) can rebuild your layout in one go |

## The mental model

Everything in Rex is one of three things, and each one sits inside the next. Get this picture into your head first and the rest of the tutorial will feel obvious.

```
Session: blog                 one per project
├── Tab 1: Code               one per job
│   ├── Pane: editor (nvim)   things you want side by side
│   └── Pane: shell (zsh)
├── Tab 2: Run
│   └── Pane: server (npm run dev)
└── Tab 3: Git
    └── Pane: git status
```

| Rex word | Think of it as | In `rex` commands it's called |
| --- | --- | --- |
| Session | A project's whole desk | session |
| Tab | One job on that desk | window |
| Pane | A sheet of paper on that job, next to others | block |

That last column trips up nearly everyone at first: the app says "tab" and "pane," while the commands say `window` and `block`. They're the same things wearing different name tags.

## Before you start

You need Rex installed and open. Installation steps live in the [official install guide](https://www.superlogical.com/rex/docs/installation), so follow that rather than a copy here that could go stale.

Then open a Rex terminal and run these three commands:

```sh
rex version   # which Rex you have
rex whoami    # your current session, tab, and pane
rex ls        # every session Rex is keeping for you
```

Two habits will save you hours over the coming weeks:

- **Ask for help early.** `rex split --help` lists every option for `split`, and the same works for any command. Reading help output is a normal part of programming, not a sign you're stuck.
- **Add `--json` when you need exact details.** Most commands print the full IDs of what they created when you pass `--json`, and you'll want those IDs from Lesson 4 onward.

**Check yourself:** can you say, out loud, which session you're in right now? If not, run `rex whoami` again and read the first line.

## Lesson 1: one session per project

**What you'll learn:** how to create, switch, rename, and close sessions.

**Why it matters:** a session holds everything for a single piece of work, so switching projects turns into one keypress instead of a hunt through windows.

1. Create a session that starts inside your project folder:

   ```sh
   rex new practice -c ~/code/practice
   ```

   The `-c` flag means "start in this folder." Leave it off and every new terminal opens in your home folder, which means typing `cd` over and over.

2. List your sessions to see the new one:

   ```sh
   rex ls
   ```

3. Rename the session you're in:

   ```sh
   rex session rename practice-run
   ```

4. In the app, press **Cmd+K** to bring up the session picker and hop between sessions.

5. When a project wraps up, close its session. This shuts every tab and pane inside it, so glance over it first to make sure nothing important is still running:

   ```sh
   rex kill practice-run
   ```

**Check yourself:** create a session, find it with `rex ls`, switch to it with Cmd+K, and close it again.

## Lesson 2: tabs and panes

**What you'll learn:** how to lay out a workspace with the keyboard and with commands.

**Why it matters:** seeing your code and its output at the same moment is the single biggest speed-up for a beginner, because you stop flipping between windows to check whether something worked.

Learn these shortcuts first, since you'll press them dozens of times a day:

| Action | Shortcut |
| --- | --- |
| New tab | Cmd+T |
| Go to tab 1, 2, 3, and so on | Cmd+1, Cmd+2, Cmd+3 |
| Next or previous tab | Ctrl+Tab, Ctrl+Shift+Tab |
| Split the pane to the right | Cmd+D |
| Split the pane below | Cmd+Shift+D |
| Move between panes | Cmd+Option+arrow keys |
| Make a pane fill the tab, and back | Cmd+Shift+Enter |
| Close the pane | Cmd+W |
| Reopen what you closed | Cmd+Shift+T |

The same moves from the command line, handy once you start writing scripts:

```sh
rex window new Server       # new tab named "Server"
rex split --split=below     # new pane under the current one
rex split --ratio 30        # new pane taking 30% of the space
rex focus 2                 # jump to tab 2
```

A layout that suits most beginner projects:

- **Tab 1, Code:** your editor on the left and a shell on the right for quick commands
- **Tab 2, Run:** the app or server you're building, one keypress away
- **Tab 3, Git:** a home for saving and reviewing your changes

**Check yourself:** press Cmd+D, then Cmd+Shift+D in the new pane. Move around with Cmd+Option+arrows, zoom one pane with Cmd+Shift+Enter, and press it again to bring the layout back.

## Lesson 3: running programs

**What you'll learn:** how to open a pane that runs a program straight away.

**Why it matters:** instead of opening a pane and then typing into it, one command does both, and the pane gets named after the program so you can spot it later.

Everything after `--` is the program you want to run. Rex's own options always go before it.

```sh
rex run -- top                          # new tab running top
rex split --focus=false -- top          # pane on the right, your cursor stays put
rex run -c ~/code/practice -- npm test  # run inside a specific folder
```

Three options clear up most of the surprises you'll hit:

| Option | What it does | Reach for it when |
| --- | --- | --- |
| `--keep-open` | Leaves the pane on screen after the program ends | You want to read test results or a one-off command's output |
| `--wait` | Makes `rex` wait for the program and report whether it succeeded | You're writing a script that needs to know pass or fail |
| `--focus=false` | Opens the pane without moving your cursor there | The program runs in the background while you keep typing |

Put together:

```sh
rex run --label Tests --keep-open --focus=false -- npm test
```

> Don't start a development server with `--keep-open`. Open a normal shell tab and type the start command there instead, so that when the server crashes or you stop it with Ctrl+C, your prompt comes back and you can start it again.

If you need shell symbols like `&&` or `|`, wrap the whole thing in `sh -c`, and put `exec` before the last command so the tab is named after your program rather than `sh`:

```sh
rex run -- sh -c 'npm install && exec npm start'
```

**Check yourself:** run `rex run --keep-open -- ls -la` and read the result. Then run it again without `--keep-open` and notice the difference.

## Lesson 4: finding your way around

**What you'll learn:** how to find anything quickly, and how to read or control a pane without switching to it.

**Why it matters:** once a workspace grows past a few panes, finding things fast matters more than building them fast.

Three shortcuts do most of the finding:

| Action | Shortcut |
| --- | --- |
| Search every action Rex offers | Cmd+Shift+P (command palette) |
| Jump to any pane, tab, or session by name | Cmd+P (go to anything) |
| Scroll back and select text with the keyboard | Cmd+Shift+C (copy mode, Esc to leave) |

Forgot a shortcut? Open the command palette and type what you're after, such as "split" or "rename." It shows the shortcut beside each action, so you pick them up as you go.

From the command line you can look into, and steer, a pane that isn't in front of you. Every pane has an ID, which you can find with `rex block ls`.

```sh
rex block ls                        # list panes and their IDs
rex capture -b <pane-id> --trim     # print what's on that pane's screen
rex send -b <pane-id> 'npm test'    # type text into it
rex send-key -b <pane-id> enter     # press Enter there
rex send-key -b <pane-id> ctrl+c    # stop whatever it's running
rex zoom <pane-id>                  # fill the tab, run again to restore
rex block close <pane-id>           # close it
```

**Check yourself:** start `top` in a background pane, read it with `rex capture`, then stop it with `rex send-key ... ctrl+c`.

## Lesson 5: your config file

**What you'll learn:** how to add your own keyboard shortcuts.

**Why it matters:** Rex works fine with no configuration at all, so this lesson is about fixing the one or two defaults that bug you, not about tweaking for its own sake.

Your config lives at `~/.config/rex/init.lua`. It's written in Lua, but you only need one pattern to start: `rex.bind("<key>", "<action>")`.

```lua
-- ~/.config/rex/init.lua

-- Cmd+E zooms the current pane, and back
rex.bind("cmd+e", "pane.zoom")

-- Ctrl+Option+arrows resize panes
rex.bind("ctrl+alt+left", "pane.resize", { direction = "left" })
rex.bind("ctrl+alt+right", "pane.resize", { direction = "right" })
```

After every change, check it and load it:

```sh
rex config check    # finds mistakes without changing anything
rex config reload   # applies the file, since Rex doesn't watch it on its own
rex keymap          # shows what each key does now
```

To find action names, look in the command palette or run `rex client ls` to get your app's label, then `rex -C <label> actions`. A shortcut set in the app's **Change Shortcut…** command wins over the file, so if a binding seems to do nothing, check there first.

Change one thing at a time, run `rex config check`, and try it before adding the next. If you break the file, Rex keeps your last working settings, so nothing is lost.

For more, see the docs on [keyboard shortcuts](https://www.superlogical.com/rex/docs/customize/keyboard-shortcuts) and [custom actions](https://www.superlogical.com/rex/docs/customize/actions).

## Lesson 6: working with an AI assistant

**What you'll learn:** how an AI coding assistant can drive Rex, and why you should still know the commands yourself.

**Why it matters:** an assistant can build a layout in seconds, but if you don't understand what it ran, you can't fix it when it goes sideways, and you end up paying for help with jobs you could do in one keystroke.

Rex ships with a [built-in agent skill](https://www.superlogical.com/rex/docs/automate/agent-skill) that teaches assistants such as Claude Code or Codex to open tabs, split panes, and read a terminal's screen with the same `rex` commands you've learned here. Install it from the app's command palette with **Install Rex for Agents**, or with `rex skill`.

Requests that work well in plain words:

- "Open a tab with my git diff."
- "Put nvim on the left and a shell on the right, 30% wide."
- "Run the tests in a background tab and tell me what failed."
- "What's the error in the Server tab?"

Read each command the assistant runs before you approve it. After a week or so you'll recognize most of them, and that's the point where you start saving real time and money.

## How Rex speeds up your day

| Before Rex | With Rex |
| --- | --- |
| Reopen and rearrange windows every morning | Press Cmd+K, pick the project, and everything is where you left it |
| Hunt through windows for the one running your server | Cmd+2 for the Run tab, or Cmd+P and type "server" |
| Stop what you're doing to watch tests finish | Run them with `--focus=false --keep-open` and check the tab when you're ready |
| Retype the same setup for every project | Save it as a [custom action](https://www.superlogical.com/rex/docs/customize/actions) and run it with one key |
| Lose a long-running job when the laptop sleeps or the app closes | The Rex server keeps it running, so you reopen the app and carry on |

## How Rex saves AI tokens

AI assistants charge by the amount of text that goes in and out, so anything that trims what you paste, or what the assistant has to read, lowers the bill. Rex helps in a handful of concrete ways. I haven't measured exact savings, so treat these as habits rather than promises.

- **Send the tail, not the whole log.** Instead of pasting an entire terminal into a chat, grab only the end: `rex capture -b <pane-id> --trim | tail -n 40`. Forty lines of an error cost far less to read than thousands of lines of scrollback.
- **Check a pane instead of re-running the job.** Builds, servers, and test runs keep going in their own panes, so an assistant can read what's already on screen rather than running the command again and pulling a whole fresh batch of output into its context.
- **Ask for pass or fail, not the full story.** `rex run --wait` hands back the program's exit status, so a script or an assistant can learn whether tests passed without reading every line they printed.
- **Do the small stuff yourself.** Splitting a pane, switching tabs, or zooming takes one shortcut. Each prompt to an assistant sends context back and forth, so skipping the prompt for one-keystroke jobs adds up over a day.
- **Understand what you approve.** When you know what `rex split --focus=false -- npm test` means, you catch a wrong command before it runs, instead of spending another few prompts untangling the result.

## A daily routine

1. **Start of the day:** press Cmd+K and pick the project's session. If it doesn't exist yet, create it with `rex new <project> -c <folder>`.
2. **First time only:** build the Code, Run, and Git tabs. Rex holds on to them, so tomorrow you skip this step.
3. **While working:** stay in Code, peek at Run with Cmd+2, and hop back with Cmd+1.
4. **Need focus?** Zoom the editor pane with Cmd+Shift+Enter.
5. **Running tests:** `rex run --label Tests --keep-open --focus=false -- <test command>`, then keep coding while they finish.
6. **Switching projects:** Cmd+K. Leave everything open, since the other session waits exactly as you left it.
7. **Project finished:** `rex kill <project>` to tidy up.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| The pane closed before you could read the output | Add `--keep-open` to `rex run` or `rex split` |
| Rex options got passed to your program and it failed | Put Rex options before `--`: `rex run --keep-open -- npm test` |
| A server pane froze after it stopped, and you can't restart it | Start servers from a normal shell tab, not with `--keep-open` |
| A new terminal opened in your home folder | Add `-c <project folder>` |
| `&&` or `\|` after `--` didn't work | Wrap the command in `sh -c '...'` |
| Your edit to `init.lua` did nothing | Run `rex config reload`, then check the app's **Change Shortcut…** list for a clash |
| `rex send` typed into the wrong program | Send to another pane's ID, never your own |
| You're not sure where you are | Run `rex whoami` |

## Cheat sheet

| Goal | Keyboard | Command |
| --- | --- | --- |
| Where am I? | | `rex whoami` |
| New session | Cmd+N | `rex new <name> -c <folder>` |
| Switch session | Cmd+K | |
| List sessions | | `rex ls` |
| New tab | Cmd+T | `rex window new <name>` |
| Go to a tab | Cmd+1 to Cmd+9 | `rex focus <number>` |
| Split right | Cmd+D | `rex split` |
| Split below | Cmd+Shift+D | `rex split --split=below` |
| Move between panes | Cmd+Option+arrows | |
| Zoom a pane | Cmd+Shift+Enter | `rex zoom <pane-id>` |
| Close a pane | Cmd+W | `rex block close <pane-id>` |
| Reopen a closed pane | Cmd+Shift+T | |
| Run a program in a new tab | | `rex run -- <program>` |
| Read a pane's output | | `rex capture -b <pane-id> --trim` |
| Find any action | Cmd+Shift+P | `rex -C <app label> actions` |
| Jump to anything | Cmd+P | |
| Copy mode | Cmd+Shift+C | |
| Reload config | | `rex config reload` |
| Help for a command | | `rex <command> --help` |

## Practice exercises

Try one a day. None of them take more than ten minutes.

- [ ] Create a `practice` session, find it with `rex ls`, and close it with `rex kill`.
- [ ] Build the Code, Run, and Git layout using only the keyboard.
- [ ] Rebuild that layout using only `rex` commands.
- [ ] Run `rex run --keep-open -- ls -la`, then run it without `--keep-open` and compare.
- [ ] Start `top` in a background pane, read it with `rex capture`, and stop it with `rex send-key`.
- [ ] Add one shortcut to `init.lua`, check it, reload it, and use it.
- [ ] Ask an assistant to set up your layout, and read every command it runs before approving it.

Once these feel easy, good next stops are [custom actions](https://www.superlogical.com/rex/docs/customize/actions), which turn your whole layout into one key, and [remote access](https://www.superlogical.com/rex/docs/linux/remote-access) for running work on another machine.

## Help this tutorial grow

I started this as the guide I wish I'd had on day one, and I'd love for it to keep growing with other people's ideas too. If you've found a shortcut that changed your day, a layout that works for your projects, a mistake that cost you an afternoon, or a lesson that should exist but doesn't yet, please add it.

A few things that would make great additions:

- Layouts and custom actions for specific kinds of projects, like web apps, data notebooks, or school assignments
- Fixes for problems you ran into that aren't in the troubleshooting table yet
- Lessons on the parts this tutorial doesn't cover, such as remote hosts, port forwarding, or Lua scripts
- Clearer wording anywhere a step felt confusing the first time you read it

Open an issue to suggest something, or send a pull request if you'd like to write it yourself. Small fixes are every bit as welcome as whole new lessons, and there's no such thing as a question too basic to ask here.

## Credits

Rex is made by [Superlogical](https://www.superlogical.com/rex/docs). Everything here is based on their documentation and on Rex 1.0.1's own `--help` output.
