# ASE-WelcomeMessage

Sends a configurable welcome chat message to a player on login, with {0} replaced by their character name.

For ARK: Survival Evolved (ArkApi 3.56). Private backup of the confirmed-working build.

- [`release`](release): the DLL and configs as running on the servers (webhooks, passwords and tokens blanked).

## How it works
- Sends a welcome chat message to each player `DelaySeconds` (default 15) after they log in, from `Sender`.
- `{0}` in `Message` is replaced with their character name; rich-text colour tags work.
- Waits until the player's chat is ready, because messaging too early breaks the client's chat.
- Replaces the old AdvancedMessages plugin.
## Install
Copy the files in [`release`](release) into `ShooterGame/Binaries/Win64/ArkApi/Plugins/WelcomeMessage/` and run `plugins.load WelcomeMessage` (or restart the server).

## Source code

The source code is kept private. This repo holds the release only.
