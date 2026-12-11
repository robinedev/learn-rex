# Rex, from the ground up

A beginner tutorial for the Rex terminal, written with neurodivergent learners in mind. If you have ADHD, are autistic, are dyslexic, or simply learn best when things are predictable and broken into small pieces, this guide is built for the way you think, and it works for everyone else too.

You'll find out what each command does and why, instead of copying it and hoping. By the end there'll be one tidy workspace per project, a layout you can rebuild in seconds, and a few habits that keep your AI assistant from using up tokens on jobs you can do yourself.

**Rex version used:** 1.0.1 on macOS. Commands come from the [official Rex docs](https://www.superlogical.com/rex/docs) and from `rex --help`.

## How this guide works

I kept the same pattern all the way through, so you never have to work out how a new section is organized:

| Every lesson has | What it tells you |
| --- | --- |
| **Time** | Roughly how long it takes, so you can decide if now is a good moment |
| **You'll learn** | The one skill the lesson teaches |
| **Why it matters** | The real problem it solves for you |
| **Steps** | Numbered actions, one thing per step |
| **You're done when** | A clear finish line, so you know when to stop |

A few promises:

- **Language is literal.** When I say "press Cmd+D," I mean exactly that. There are no hidden meanings or idioms to decode.
- **Every lesson is a safe stopping point.** You can close this page after any section and pick up later without losing anything.
- **Nothing here can break your computer.** The worst case is a pane you shut by mistake, and Cmd+Shift+T reopens it.
- **Skipping is fine.** Lessons 1 and 2 are the core. Everything after that is optional and can be done in any order.

## Start here if you only have 5 minutes

If you read nothing else, these three shortcuts cover most of what Rex gives you:

| Press | What happens |
| --- | --- |
| Cmd+K | Switch between projects |
| Cmd+D | Divide the screen so you can see two things at once |
| Cmd+Shift+T | Undo closing something |

Come back for the lessons when you're ready.

## Contents

- [What Rex is](#what-rex-is)
- [The mental model](#the-mental-model)
- [Before you start](#before-you-start)
- [Lesson 1: one session per project](#lesson-1-one-session-per-project) (core)
- [Lesson 2: tabs and panes](#lesson-2-tabs-and-panes) (core)
- [Lesson 3: running programs](#lesson-3-running-programs)
- [Lesson 4: finding your way around](#lesson-4-finding-your-way-around)
- [Lesson 5: your config file](#lesson-5-your-config-file)
- [Lesson 6: working with an AI assistant](#lesson-6-working-with-an-ai-assistant)
- [Rex features that help with focus and switching tasks](#rex-features-that-help-with-focus-and-switching-tasks)
- [How Rex speeds up your day](#how-rex-speeds-up-your-day)
- [How Rex saves AI tokens](#how-rex-saves-ai-tokens)
- [A daily routine](#a-daily-routine)
- [Troubleshooting](#troubleshooting)
- [Cheat sheet](#cheat-sheet)
- [Practice exercises](#practice-exercises)
- [Help this tutorial grow](#help-this-tutorial-grow)

## What Rex is

Rex is a terminal app that groups all the windows for one project into a single named workspace. It stays alive even after you quit the app.

It solves three common problems:

| Problem | What Rex does about it |
| --- | --- |
| Too many terminal windows open at once | Puts your editor, server, tests, and git into one workspace, using tabs and side-by-side panes |
| Losing your place when you close things or step away | Keeps programs running, so reopening the app shows everything exactly where you left it |
| Setting up the same layout every day | Gives every action a `rex` command, so a script or an assistant can build your layout in one go |

## The mental model

Everything in Rex is one of three things, and each one sits inside the next one.

```
Session: blog                 one per project
├── Tab 1: Code               one per job
│   ├── Pane: editor (nvim)   things you want to see side by side
│   └── Pane: shell (zsh)
├── Tab 2: Run
│   └── Pane: server (npm run dev)
└── Tab 3: Git
    └── Pane: git status
```

| Rex word | What it is | What `rex` commands call it |
| --- | --- | --- |
| Session | Everything for one project | session |
| Tab | One job within that project | window |
| Pane | One terminal inside a tab, next to others | block |

One thing to remember: the app uses the words "tab" and "pane," but the commands use `window` and `block`. They mean the same things. This is the most common source of confusion, so it's worth noticing now.

## Before you start

**Time:** about 5 minutes

**You'll learn:** how to check that Rex works and see where you are.

**Why it matters:** getting your bearings before you change anything takes away a lot of guesswork.

1. Set up Rex by following the [official install guide](https://www.superlogical.com/rex/docs/installation).
2. Open Rex.
3. Run these three commands, one at a time:

   ```sh
   rex version   # shows which Rex you have
   rex whoami    # shows your current session, tab, and pane
   rex ls        # lists every session Rex is keeping for you
   ```

Two habits worth building from the start:

- **Use `--help` whenever you're unsure.** For example, `rex split --help` lists every option for `split`. Looking things up is a normal part of programming, and nobody memorizes everything.
- **Add `--json` when you need exact details.** Most commands then print the full ID of what they created. IDs come up again from Lesson 4 onward.

**You're done when:** `rex whoami` prints your session name and you can find that same label in the `rex ls` list.

## Lesson 1: one session per project

**Time:** about 10 minutes

**You'll learn:** how to create, switch, rename, and close sessions.

**Why it matters:** each project gets its own space, so moving between projects takes one keypress and you don't have to search through windows.

1. Create a session that starts inside your project:

   ```sh
   rex new practice -c ~/code/practice
   ```

   `-c` means "start in this folder." Without it, every new terminal opens in your home directory, and you'd need to type `cd` each time.

2. List your sessions and find `practice`:

   ```sh
   rex ls
   ```

3. Rename the session you're in:

   ```sh
   rex session rename practice-run
   ```

4. In the app, press **Cmd+K**. This opens the session picker. Choose a session to switch to it.

5. Close the session when you no longer need it. This closes every tab and pane inside it, so check nothing important is running first:

   ```sh
   rex kill practice-run
   ```

**You're done when:** you've created a session, found it with `rex ls`, switched to it with Cmd+K, and closed it.

## Lesson 2: tabs and panes

**Time:** about 15 minutes

**You'll learn:** how to arrange a workspace, with the keyboard and with commands.

**Why it matters:** seeing your code and its result at the same time means you stop switching windows to check whether something worked, and you hold less in your head at once.

Learn these shortcuts first. You'll use them many times a day:

| Action | Shortcut |
| --- | --- |
| New tab | Cmd+T |
| Go to tab 1, 2, 3, and so on | Cmd+1, Cmd+2, Cmd+3 |
| Next or previous tab | Ctrl+Tab, Ctrl+Shift+Tab |
| Split the pane to the right | Cmd+D |
| Add a pane underneath | Cmd+Shift+D |
| Move between panes | Cmd+Option+arrow keys |
| Make one pane fill the tab, and back | Cmd+Shift+Enter |
| Close the pane | Cmd+W |
| Reopen what you closed | Cmd+Shift+T |

The same actions as commands, useful later when you write scripts:

```sh
rex window new Server       # new tab named "Server"
rex split --split=below     # new pane under the current one
rex split --ratio 30        # new pane that takes 30% of the space
rex focus 2                 # go to tab 2
```

A layout that works for most beginner projects:

- **Tab 1, Code:** your editor on the left, a shell on the right for quick commands
- **Tab 2, Run:** the app or server you're building
- **Tab 3, Git:** for saving and reviewing your changes

Keeping the same layout in every project means your hands learn where things are, and you spend less effort finding them.

1. Press Cmd+D to divide the screen in two.
2. In the new pane, use Cmd+Shift+D to split it once more.
3. Move between the sections with Cmd+Option+arrow keys.
4. Choose one and hit Cmd+Shift+Enter so it fills the whole tab.
5. Tap that same shortcut a second time to bring the layout back.

**You're done when:** you can split, move between, zoom, and close panes without looking at the table.

## Lesson 3: running programs

**Time:** about 15 minutes

**You'll learn:** how to open a pane that runs a program straight away.

**Why it matters:** one command opens the pane and starts the program, and Rex labels that space after whatever it's running so you can find it later.

The rule: Rex's own settings go first, then `--`, then whatever you want to run.

```sh
rex run -- top                          # new tab running top
rex split --focus=false -- top          # pane on the right, your cursor stays where it is
rex run -c ~/code/practice -- npm test  # run inside a specific folder
```

Three options solve most of the surprises:

| Option | What it does | Use it when |
| --- | --- | --- |
| `--keep-open` | Keeps the pane on screen after the program ends | You want to read test results or a short command's output |
| `--wait` | Waits for it to finish and reports whether it succeeded | A script needs to know if something passed or failed |
| `--focus=false` | Opens the pane without moving your cursor there | You want to keep typing where you are |

All three together:

```sh
rex run --label Tests --keep-open --focus=false -- npm test
```

> Don't start a development server with `--keep-open`. Open a normal shell tab and type the launch command there instead. Then, if the server stops or you press Ctrl+C, you get your prompt back and can run it again.

If you need shell symbols like `&&` or `|`, put the whole command inside `sh -c '...'`. Put `exec` before the last command so the tab shows your program's name instead of `sh`:

```sh
rex run -- sh -c 'npm install && exec npm start'
```

**You're done when:** you've run `rex run --keep-open -- ls -la`, read the result, then run it without `--keep-open` and seen the pane close on its own.

## Lesson 4: finding your way around

**Time:** about 15 minutes

**You'll learn:** how to find anything quickly, and how to read or control a pane without switching to it.

**Why it matters:** once a workspace has many panes, locating things quickly becomes more useful than building them quickly.

Three shortcuts handle most of the searching:

| Action | Shortcut |
| --- | --- |
| Look up anything Rex can do | Cmd+Shift+P (command palette) |
| Go to any pane, tab, or session by typing its name | Cmd+P |
| Scroll back and select text with the keyboard | Cmd+Shift+C (copy mode; press Esc to leave) |

You don't need to memorize shortcuts. Open the command palette, type what you want (for example "split" or "rename"), and it shows the shortcut next to each action. You'll learn them by using them.

You can also read and control a pane that isn't in front of you. Every pane has an ID, which `rex block ls` shows you.

```sh
rex block ls                        # list panes and their IDs
rex capture -b <pane-id> --trim     # print what's on that pane's screen
rex send -b <pane-id> 'npm test'    # type text into it
rex send-key -b <pane-id> enter     # press Enter in it
rex send-key -b <pane-id> ctrl+c    # stop whatever it's running
rex zoom <pane-id>                  # make it fill the tab; run again to undo
rex block close <pane-id>           # close it
```

**You're done when:** you've started `top` in a background pane, read it with `rex capture`, and stopped it with `rex send-key -b <pane-id> ctrl+c`.

## Lesson 5: your config file

**Time:** about 15 minutes

**You'll learn:** how to add your own keyboard shortcuts.

**Why it matters:** if a default shortcut doesn't fit how your hands or brain work, you can change it. Rex works without any configuration, so only adjust what bothers you.

Your config file is `~/.config/rex/init.lua`. It's written in a language called Lua, but you only need one pattern: `rex.bind("<key>", "<action>")`.

```lua
-- ~/.config/rex/init.lua

-- Cmd+E makes the current pane fill the tab, and back
rex.bind("cmd+e", "pane.zoom")

-- Ctrl+Option+arrows resize panes
rex.bind("ctrl+alt+left", "pane.resize", { direction = "left" })
rex.bind("ctrl+alt+right", "pane.resize", { direction = "right" })
```

After every change, run these three commands:

```sh
rex config check    # finds mistakes without changing anything
rex config reload   # applies the file (Rex doesn't do this on its own)
rex keymap          # shows what each key does now
```

To find action names, search the command palette, or run `rex client ls` to get your app's label and then `rex -C <label> actions`. A key binding set inside the app with **Change Shortcut…** takes priority over the file, so if a binding does nothing, check there first.

Edit one thing at a time, then run `rex config check`, then try it. If the file has a mistake, Rex keeps using your last working settings, so you can't lock yourself out.

For more, see the docs on [keyboard shortcuts](https://www.superlogical.com/rex/docs/customize/keyboard-shortcuts) and [custom actions](https://www.superlogical.com/rex/docs/customize/actions).

**You're done when:** you've added one shortcut, `rex config check` shows no errors, and the new key does what you expect.

## Lesson 6: working with an AI assistant

**Time:** about 10 minutes

**You'll learn:** how an AI coding assistant can control Rex, and why you should still understand the commands.

**Why it matters:** a helper like this can build a layout for you, but if you can't follow what it ran, you can't fix it when something goes wrong, and you pay for help with jobs that take you one keystroke.

Rex includes a [built-in agent skill](https://www.superlogical.com/rex/docs/automate/agent-skill) that teaches assistants such as Claude Code or Codex to open tabs, split panes, and read a terminal's screen with the same `rex` commands from this guide. Add it from the command palette with **Install Rex for Agents**, or run `rex skill`.

Requests you can make in plain words:

- "Open a tab with my git diff."
- "Put nvim on the left and a shell on the right, 30% wide."
- "Run the tests in a background tab and tell me what failed."
- "What's the error in the Server tab?"

Read each command the assistant runs before you approve it. After a week or so you'll recognize most of them.

**You're done when:** you've asked an assistant to build your layout and you can explain what each command it ran does.

## Rex features that help with focus and switching tasks

These come from the Rex for Mac app. Each one targets a specific difficulty that many neurodivergent people deal with every day.

| If this is hard for you | Rex feature | How to use it |
| --- | --- | --- |
| Getting back into a task after an interruption | Sessions keep running and restore exactly as you left them | Press Cmd+K and choose the project |
| Remembering where you meant to return to | **Mark as Unread** puts a dot on a tab or pane | Press Cmd+Option+U |
| Too much on screen at once | **Zoom Pane** hides everything except the terminal you're using | Use Cmd+Shift+Enter, and again to restore |
| Worrying about closing the wrong thing | **Undo Close** brings back the last pane you shut | Press Cmd+Shift+T, and repeat for earlier ones |
| Notifications pulling your attention away | **Mute Tab** silences a tab's alerts | Search "Mute Tab" in the command palette |
| Remembering shortcuts | **Command palette** lets you search by name | Press Cmd+Shift+P and type what you want |
| Finding one thing among many | **Go to Anything** jumps straight to it | Hit Cmd+P and enter part of the title |

## How Rex speeds up your day

| Without Rex | With Rex |
| --- | --- |
| Reopening and arranging windows every morning | Press Cmd+K, choose the project, and everything is where you left it |
| Searching for the window that's running your server | Hit Cmd+2 for the Run tab, or Cmd+P and type "server" |
| Waiting and watching while tests run | Run them with `--focus=false --keep-open` and check the tab when you're ready |
| Typing the same setup for every project | Save it as a [custom action](https://www.superlogical.com/rex/docs/customize/actions) and run it with one key |
| Losing a long job when the laptop sleeps or the app closes | The Rex server keeps it running, so you reopen the app and continue |

## How Rex saves AI tokens

AI assistants charge for the amount of text that goes in and out. Anything that reduces what you paste, or what the assistant has to read, lowers the cost. I haven't measured exact savings, so treat these as habits rather than guarantees.

- **Send the end of the output, not all of it.** Instead of pasting a whole terminal into a chat, copy only the last part: `rex capture -b <pane-id> --trim | tail -n 40`. Forty lines of an error cost much less to read than thousands of rows of history.
- **Check a pane before repeating the job.** Builds, servers, and tests keep going in their own panes, so an assistant can look at what's already on screen rather than starting the command over and taking in a whole new batch of output.
- **Ask for pass or fail, not the full log.** `rex run --wait` returns the program's exit status, so a script or a helper can learn whether your checks succeeded without reading every line.
- **Do small actions yourself.** Splitting a pane or switching tabs takes one shortcut. Every request to an assistant sends text back and forth, so handling one-keystroke jobs on your own adds up over a day.
- **Understand what you approve.** When you know what `rex split --focus=false -- npm test` means, you can spot a wrong command before it runs, instead of spending more requests fixing the result.

## A daily routine

A fixed routine leaves fewer decisions at the start of the day. Change the details to fit your project.

1. **Start of the day:** press Cmd+K and choose the project's session. If it doesn't exist yet, create it with `rex new <project> -c <folder>`.
2. **First time only:** create the Code, Run, and Git tabs. Rex keeps them, so you don't repeat this tomorrow.
3. **While working:** stay in Code. Press Cmd+2 to check Run, and Cmd+1 to come back.
4. **When you need to focus:** press Cmd+Shift+Enter to make the editor fill the screen.
5. **Before a break:** press Cmd+Option+U on the pane you want to come back to, so it's marked when you return.
6. **Running tests:** `rex run --label Tests --keep-open --focus=false -- <test command>`, and keep working while they run.
7. **Switching projects:** press Cmd+K. You don't need to close anything, because the other session stays exactly as it was.
8. **Project finished:** run `rex kill <project>`.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| The pane closed before you could read the output | Add `--keep-open` to `rex run` or `rex split` |
| Rex options were passed to your program and it failed | Put Rex options before `--`: `rex run --keep-open -- npm test` |
| A server pane stopped responding after the program ended | Launch servers from a normal shell tab, not with `--keep-open` |
| A new terminal opened in your home folder | Add `-c <project folder>` |
| `&&` or `\|` after `--` didn't work | Put the command inside `sh -c '...'` |
| Your change to `init.lua` did nothing | Run `rex config reload`, then check the app's **Change Shortcut…** list for the same key |
| `rex send` typed into the wrong program | Send to another pane's ID, never your own |
| You closed something by accident | Press Cmd+Shift+T |
| You don't know where you are | Run `rex whoami` |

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
| Add a pane underneath | Cmd+Shift+D | `rex split --split=below` |
| Move between panes | Cmd+Option+arrows | |
| Zoom a pane | Cmd+Shift+Enter | `rex zoom <pane-id>` |
| Close a pane | Cmd+W | `rex block close <pane-id>` |
| Reopen a closed pane | Cmd+Shift+T | |
| Mark to come back to | Cmd+Option+U | |
| Run a program in a new tab | | `rex run -- <program>` |
| Read a pane's output | | `rex capture -b <pane-id> --trim` |
| Find any action | Cmd+Shift+P | `rex -C <app label> actions` |
| Go to anything | Cmd+P | |
| Copy mode | Cmd+Shift+C | |
| Reload config | | `rex config reload` |
| Help for a command | | `rex <command> --help` |

## Practice exercises

One a day is plenty. Each takes about 10 minutes or less, and you can tick them off as you go.

- [ ] Create a `practice` session, find it with `rex ls`, and close it with `rex kill`.
- [ ] Build the Code, Run, and Git layout using only the keyboard.
- [ ] Recreate that arrangement with nothing but `rex` commands.
- [ ] Run `rex run --keep-open -- ls -la`, then run it without `--keep-open` and compare.
- [ ] Start `top` in a background pane, read it with `rex capture`, and stop it with `rex send-key`.
- [ ] Add one shortcut to `init.lua`, check it, reload it, and use it.
- [ ] Ask an assistant to build your layout, and read every command before approving it.

When these feel easy, two good next topics are [custom actions](https://www.superlogical.com/rex/docs/customize/actions), which set up your whole workspace with one key, and [remote access](https://www.superlogical.com/rex/docs/linux/remote-access), for running work on another computer.

## Help this tutorial grow

I made this the guide I wish I'd had on my first day, and I'd love for it to keep growing with other people's ideas. If something helped you, confused you, or is missing, please add it.

Additions that would help most:

- Layouts and custom actions for specific kinds of projects, such as web apps, data notebooks, or school assignments
- Fixes for problems you hit that aren't in the troubleshooting table yet
- Lessons on topics this guide doesn't cover yet, such as remote hosts, port forwarding, or Lua scripts
- Clearer wording anywhere a step was confusing the first time you read it
- Tips from your own experience of learning to code as a neurodivergent person

Open an issue to suggest something, or send a pull request if you'd like to write it yourself. Small fixes are as welcome as whole new lessons, and no question is too basic.

## Credits

Rex is made by [Superlogical](https://www.superlogical.com/rex/docs). Everything here is based on their documentation and on Rex 1.0.1's own `--help` output.
