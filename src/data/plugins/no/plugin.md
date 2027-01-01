---
id: 45B3993BC5C241E3A2EB468335BC5518
images:
  - images/05-post-input.png
  - images/03-settings-key.png
tags:
  - Social Media
  - Productivity
  - Utilities
---

Post a single line of text to Nostr, without opening a client.

Type `no <text>` in Flow Launcher and press Enter. That is all this plugin does: no timeline, no reactions, no replies.

## Features

- One-line posting only (kind 1), with a 10,000-character limit that guards against accidental pastes
- No notification when every relay accepts the post; a notification appears only when some relays do not, with their names and reasons
- Posting relays editable in the settings panel. The defaults are three Japanese relays (`relay-jp.nostr.wirednet.jp`, `yabu.me`, `r.kojira.io`); change them to your own relays if you prefer. I do not know which relays are standard for users outside Japan, so none are included by default
- The secret key is stored in Windows Credential Manager, never in a file or in Flow Launcher's settings JSON. The settings input is masked, and the key can be switched or deleted from the settings panel
- Settings, candidates, and notifications follow Flow Launcher's language setting (Japanese / English)

## Getting started

1. Install the plugin with `pm install nostr`.
2. Open Flow Launcher settings, go to Plugins, then **no**, paste your secret key (`nsec1...`), and save.
3. Optional: in Settings, Hotkeys, Custom Query Hotkeys, register `no ` (with a trailing space) and assign a key such as `Ctrl+Alt+N`.
4. Press the hotkey, type your text, and press Enter.

This plugin was built 100% with generative AI.
