# Quick replies for vimsapp

A plugin for [vimsapp](https://github.com/ls30378/vimsapp), the WhatsApp client for the terminal. Write `;name` in a message, press `Enter`, and the text you saved under that name takes its place. You see the full text first; `Enter` again sends it.

## Install

In vimsapp, run:

```
:plugin add ls30378/vimsapp-quick-replies
```

vimsapp shows what the plugin wants to be allowed to do. `y` installs it and turns it on.

## Your texts

Write them in `~/.config/vimsapp/plugin-settings/quick-replies.json` (this is the place on Linux):

```json
{ "replies": { "omw": "On my way!", "addr": "12 Example Street" } }
```

A name can have letters `a-z`, digits, `-` and `_`. Changes to the file count from the next message on. `:replies` lists your names.

## Permissions

`messages.read`, because the plugin has to see what you write to replace `;name` in it. vimsapp describes this as reading your chats too, as it is one permission. The plugin only looks at the text you are about to send, keeps nothing, and can't reach the internet.

## Licence

[GNU GPL](LICENSE), version 3 or later, like vimsapp.
