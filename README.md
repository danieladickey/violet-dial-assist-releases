# Violet Dial Assist

A call-along page and Windows app for phone support techs, used with [Violet Dial](https://github.com/danieladickey/violet-dial): note boxes, a call timer, caller ID pop-ups, and a ready-made ticket note. AI agents are optional.

## Install (Windows)

1. Install [Python 3](https://www.python.org/downloads/) and tick "Add python.exe to PATH".
2. Download violet-dial-assist.zip from the [latest release](https://github.com/danieladickey/violet-dial-assist-releases/releases/latest) and unzip it to `%USERPROFILE%\Scripts\VioletDialAssist`.
3. Double-click `start.bat`. The app installs within a few minutes and opens; use it from then on (Start menu > Violet Dial Assist). Enter your first name and extension when asked.
4. Put your company's `org.json` in `%LOCALAPPDATA%\VioletDial` (`org.example.json` shows the format).

## Use

- Keep the app in the tray (the X button) to keep getting call pop-ups; quitting it stops them.
- For the call bar, turn on Violet Dial > Settings > Calls > "Open Violet Dial Assist on every call".
- Updates install by themselves while the PC is idle. Your settings and `org.json` are never touched.

## Your data

Notes stay on your PC (`%LOCALAPPDATA%\VioletDialAssist\data`); cleared calls are kept 48 hours.

## Help

[Report a bug or idea](https://github.com/danieladickey/violet-dial-assist-releases/issues/new/choose), or email danieladickey@gmail.com. AI agents: read `AGENTS.md` (in the zip).
