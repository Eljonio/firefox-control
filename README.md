# firefox-control

Control your everyday Firefox from the terminal, or from Claude Code, over WebDriver BiDi. No extension, no separate browser profile, and background tabs work without stealing focus.

| File | What it does |
|---|---|
| `bin/firefox-remote` | Restarts Firefox with remote control on `127.0.0.1:9222` and brings the tabs back; `off` returns it to normal |
| `bin/ffctl` | Tabs, page text, JavaScript, clicks, typing, screenshots, file inputs, network log, API calls from inside a tab |
| `bin/ff-session-tabs` | Lists tabs from the saved session file, including ones Firefox has not loaded yet |
| `skill/firefox-control` | Skill for Claude Code: how to use the tools and what to watch out for |

## Install

Tested on Ubuntu 24.04 with Firefox from snap. `firefox-remote` and `ff-session-tabs` use snap paths, so other builds need those edited.

```bash
pip install websockets          # Python 3; or: sudo apt install python3-websockets
cp bin/* ~/bin/                 # any folder in PATH
cp -r skill/firefox-control ~/.claude/skills/
```

## Use

```bash
firefox-remote                  # Firefox restarts, tabs come back
ffctl tabs
ffctl open https://example.com
ffctl text example.com
ffctl shot example.com page.png
firefox-remote off
```

Command help and messages are in Russian.

## Security

While remote control is on, any program on your computer can drive the browser with all your logins. The port listens on localhost only. Turn it off when you are done. Sites can see that the browser is automated, and some refuse to sign you in.
