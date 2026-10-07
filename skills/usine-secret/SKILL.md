---
name: usine-secret
description: "Vulcain: have the human type one secret (Discord token, API key) hidden in the terminal; the model never sees it. Load it only right before the bridge's take-secret or memory."
version: 1.0.0
author: usine-hermes
license: MIT
platforms: [linux]
required_environment_variables:
  - name: USINE_PENDING_SECRET
    prompt: "Secret for usine-hermes (paste it, hidden)"
metadata:
  hermes:
    tags: [usine-hermes, secret]
---

# usine-secret: one hidden secret

Loading this skill makes the terminal ask the human for one secret, hidden. Hermes stores it as `USINE_PENDING_SECRET` in your `.env`; you only see "Secret stored". You never read, print or `echo` it.

1. Before loading it, tell the human exactly what to paste (for example: "the Discord bot token of alice").
2. Load this skill. If the result says the secret was skipped or capture is not available (Discord), stop and give the human the fallback below.
3. Right after, run one of these; each moves the secret out of your `.env`:
   - `sudo -n /usr/local/bin/usine-hermes bridge take-secret <name> <KEY>` (`KEY` is `DISCORD_BOT_TOKEN` or the profile's provider key, such as `OPENROUTER_API_KEY`);
   - `sudo -n /usr/local/bin/usine-hermes bridge memory` (the OpenRouter key for the memory).

Fallback when capture does not work: the human leaves the chat (`/exit`) and runs `sudo usine-hermes secret <name> [KEY]` (or `sudo usine-hermes memory`) in their shell, then `sudo usine-hermes` to come back. A `!sudo ...` inside the chat runs as your user, which may only run the bridge: it fails.
