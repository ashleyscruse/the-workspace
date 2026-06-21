# The Workspace Guide

You forked the repo. Now what.

## What this is

It's a folder of plain files. The same kind your laptop already opens. Because they're plain, everything reads them. Your laptop reads them. Your AI reads them. Your apps read them. Your editor opens them. The same folder. Every tool.

Everything you care about lives in one place. Your notes. Your projects. The business. Your network. The ideas you keep losing across seven different apps. One folder. Yours.

## The nine folders

**01 hub.** Your homepage. Maps of content. Where you go to remember what you're doing.

**02 inbox.** Where everything lands first. Fleeting thoughts. Raw captures. Anything you haven't decided what to do with.

**03 journal.** Daily, weekly, monthly notes. Your written record.

**04 projects.** Bounded work. Has a start and an end.

**05 areas.** Ongoing work. No end. Roles. Responsibilities.

**06 resources.** Reference material. People you know. Companies and institutions. Playbooks you reuse.

**07 archive.** Done. Dropped. Out of season.

**08 notes.** Permanent notes. The thinking you keep.

**09 system.** Templates. Snippets. Config. The internal plumbing.

## Pointing your AI at it

### Claude Code

```bash
cd path/to/the-workspace
claude
```

That's it. Claude Code reads the folder. Ask it anything about your work.

### Claude in cowork mode

Use the file system tool to give Claude access to the workspace folder. Start a conversation. It can read every file.

### Any other LLM

If your LLM can read files, it can read this. Point it at the folder. It works.

## The rules

Three of them.

**One file per thing.** One project file. One person file. One topic file. Don't bury units of work inside other files.

**Top-level metadata.** The first lines of each file should tell your AI what it's looking at. Use frontmatter (`---` at the top with key-value pairs) for anything structured.

**Wikilinks for connections.** When file A references file B, write `[[B]]`. Your AI can follow.

## What's next

Start dropping your files in. Use `04 projects/` for active work. Use `06 resources/` for the people and orgs you keep referring to. Let `02 inbox/` catch everything else.

When you want help, ask your AI. It can see what you can see.

— Ashley
[ashleyscruse.com](https://ashleyscruse.com)
