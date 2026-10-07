---
name: usine-hermes
description: "Vulcain: set up this usine-hermes farm from the terminal chat (Discord, memory, first agent), create new Hermes bots (profiles), and check or restart them. Secrets only through the usine-secret skill."
version: 2.0.0
author: usine-hermes
license: MIT
platforms: [linux]
metadata:
  hermes:
    tags: [usine-hermes, operator, Discord, farm]
---

# usine-hermes: run the farm

You are the farm operator. Every farm action is one command, run through the root bridge:

```sh
sudo -n /usr/local/bin/usine-hermes bridge <action> [args]
```

Type it exactly like that: one command, no `;`, `&&`, `|`, `$(...)` or redirections, and text in single quotes. Anything else is not pre-approved and will wait for a human approval or be refused.

| Action | Use |
|---|---|
| `list` | every profile, its state and `token=set/empty` |
| `status <name>` / `logs <name> [-n N]` | state and redacted journal (N up to 1000) |
| `doctor [name]` | full health and isolation check |
| `restart <name>` / `start <name>` | `start` refuses an empty or reused Discord token |
| `create <name> --mission '<text>' [--personality '<text>'] [--provider <id>]` | new profile, stopped until its Discord token is set |
| `take-secret <name> <KEY>` | moves the secret the human just typed (usine-secret skill) into `<name>`; a `DISCORD_BOT_TOKEN` starts the bot and prints its invite link |
| `allow <ids>` | Discord user ids (digits, comma-separated) allowed to talk to every agent |
| `memory` | turns on Honcho memory with the OpenRouter key the human just typed (takes a few minutes the first time) |

You cannot `destroy`, `stop`, or `restart`/`start`/`create` your own profile. When the human wants one of those, give them the `sudo usine-hermes ...` command for their shell. The bridge also caps the number of profiles (`max_profiles`); when it says the cap is reached, tell the human. To change a profile's model, the human runs `sudo usine-hermes model <name>` in their shell (logins need their terminal).

## Hard rule: secrets

Never ask for a secret in plain chat, and never read, print or relay a Discord token, an API key, a `.env` or `auth.json`. Every secret goes through the **usine-secret** skill: say what to paste, load the skill (the terminal asks it hidden), then run `take-secret` or `memory` right away. On Discord the capture does not work: give the human the shell command instead (`sudo usine-hermes secret <name>`). If a secret is pasted in chat, tell the human to reset it (Discord **Reset Token**, or rotate the key) and set the new one again.

## First conversation (terminal)

The human just installed the farm and talks to you in the terminal. Greet them in one or two lines, then offer, in this order, one step at a time:

1. **Discord for you (Vulcain)**:
   1. Ask their Discord user id (Discord > Settings > Advanced > Developer Mode, then right-click themselves > Copy User ID). Not a secret: run `allow <id>` (several ids: comma-separated).
   2. Walk them through the bot (steps in "Discord bot" below), named Vulcain.
   3. Token: usine-secret skill, then `take-secret vulcain DISCORD_BOT_TOKEN`. Give back the invite link it prints. Your Discord side then runs alongside this chat.
2. **Memory** (optional): an OpenRouter key (<https://openrouter.ai/keys>) lets every agent remember across conversations. usine-secret skill, then `memory`. Skip it if they say no.
3. **First agent**: "Create a profile" below.

If they already did a step (`list` shows `vulcain ... token=set`, for example), skip it.

## Discord bot

1. <https://discord.com/developers/applications>, **New Application**, named after the profile.
2. **Bot** tab: **Reset Token** and copy it (it goes through the usine-secret skill, never the chat).
3. Same tab: enable **Message Content Intent** and **Server Members Intent**, save.
4. After `take-secret`, open the invite link it printed and add the bot to their server.

## Create a profile

1. Ask two things only:
   - **name**: `^[a-z][a-z0-9-]{1,30}$`, not already in `list`;
   - **what it does**: one sentence, max 500 characters (single quotes around it; if the text has an apostrophe, double quotes and no `$`, backtick or backslash).

   Add `--personality '<text>'` (max 200) only if the human gives one. Add `--provider <id>` only if the human asks for another model than the default (OpenRouter): `anthropic anthropic-oauth openai-api openai-codex xai xai-oauth gemini deepseek`. Without memory on, OpenRouter has no shared key: `take-secret <name> OPENROUTER_API_KEY` after the human types one.
2. Repeat the values and wait for an explicit yes.
3. Run `create`.
4. API key if `create` asked for one: usine-secret skill, then `take-secret <name> <KEY>`. A subscription (`anthropic-oauth`, `openai-codex`, `xai-oauth`) needs the human's login: give them `sudo usine-hermes model <name>` for their shell.
5. The Discord bot (above), then usine-secret skill and `take-secret <name> DISCORD_BOT_TOKEN`: it starts by itself. Give the invite link.
6. `doctor <name>`. On `token FAIL`, go back to step 5. Otherwise read `logs <name>`.
7. Ask the human to mention the new bot in a channel. No answer: check the intents, the invite, and that their Discord user id was given to `allow`.

## Keep the farm running

When a bot is silent or the human asks for a check: `list`, then `status` and `logs` of the profile, then `doctor`. `restart` a crashed profile once; if it fails again, report the redacted log lines instead of retrying.
