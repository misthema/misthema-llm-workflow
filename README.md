# misthema-llm-workflow

My working setup for coding agents: the system prompts they read, and the custom
slash-commands I type to them. These are the files I actually keep editing, not a
framework or a plugin set.

Nothing here runs on its own. They are text files that an agent loads as
instructions.

## Layout

```
global/
  SYSTEM.md                        # global system prompt, applies to every project
projects/
  eotg-sharp/
    APPEND_SYSTEM.md               # project addendum, layered on top of the global prompt
    prompts/                       # custom slash-commands for that project
      brainstorm.md
      code.md
      debug.md
      ingest.md
      kb.md
      plan.md
      playtest.md
      research.md
      review.md
```

## Where each file plugs in

The live originals sit outside this repo. The two levels stack: the global prompt
sets general behaviour, the project addendum narrows it for one codebase.

| File here | Live location that the agent reads |
| --- | --- |
| `global/SYSTEM.md` | `~/.pi/agent/SYSTEM.md` |
| `projects/eotg-sharp/APPEND_SYSTEM.md` | `<project>/.pi/APPEND_SYSTEM.md` |
| `projects/eotg-sharp/prompts/*.md` | `<project>/.pi/prompts/*.md` |

Slash-commands are named after the command they define: `plan.md` is `/plan <scope>`,
`code.md` is `/code <task>`, and so on.

## Keeping the copies fresh

The copies here are snapshots on purpose, and the repos stay separate: change a
prompt in a project and nothing moves here until you copy it yourself.

```bash
cd ~/llm-workflow
cp ~/.pi/agent/SYSTEM.md                                    global/SYSTEM.md
cp ~/RiderProjects/EotG-sharp/.pi/APPEND_SYSTEM.md          projects/eotg-sharp/APPEND_SYSTEM.md
cp ~/RiderProjects/EotG-sharp/.pi/prompts/*.md              projects/eotg-sharp/prompts/
git diff                                 # look at what moved
git add -A && git commit -m "update prompts"
git push
```

The paths are the ones in the table above, so adjust them to wherever your own
prompts live. Do the copy in that direction only - copying the other way overwrites
what the agent actually reads.

I keep a private helper script that runs those three copies at once, and that also
drops a slash-command here when it was deleted at the source. It is not shared: it
just hardcodes my own machine.

## Restoring on a new machine

Copy the files back to the locations in the table above, creating the folders as
needed. Nothing else to install.

## What is deliberately not here

Only the prompt and command files. Credentials, model settings, session logs,
subagent role files and skills stay out - either they are private, or I do not use
them enough to be worth presenting as part of this setup.
