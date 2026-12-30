# Claude Code rules for when you are on your phone

Four rules for `CLAUDE.md`. They make Claude Code easier to steer from a phone through [Remote Control](https://code.claude.com/docs/en/remote-control): short replies, numbered choices, and a stop before anything you cannot undo.

## Use it

1. Copy the text of [`CLAUDE-away.md`](CLAUDE-away.md) into the `CLAUDE.md` in your project.
2. Start a new Claude Code session.
3. Test it. Ask: `Where should this project keep its logs? Give me options.` You should get numbered choices with one recommended.

Delete any rule that does not fit your work.

## Before you rely on it

- Rules in `CLAUDE.md` are instructions, and Claude can miss one. For anything that publishes, pays, deletes or pushes, keep Claude Code's permission prompts on as well.
- The PC has to stay awake and online. On Windows, `powercfg /query SCHEME_CURRENT SUB_SLEEP` shows your sleep timers. Mine was set to three hours and I had forgotten about it.
- Written for Claude Code 2.1.358 on Windows 11, December 2026.

## The paid kit

I also sell [Away From Desk](https://leftrunning.gumroad.com/l/iwgds), a $19 kit with a longer rule set, a Windows check script, a skill that lets a new session resume unfinished work, a setup guide, and notes on five failures from my own PC. The four rules here work without it.

## License

MIT. AI tools helped write this. Independent project, not made or endorsed by Anthropic.
