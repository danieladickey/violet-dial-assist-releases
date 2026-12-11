# Violet Dial Assist

A call-along page for phone support techs. It runs on your own PC at http://localhost:8766/ and works with Violet Dial (https://github.com/danieladickey/violet-dial): note boxes for the call, a call timer, a ready-made ticket note, and, if you use AI agents, a live transcript, Next steps, and a "Say next" line.

This repo holds release files only (zip and latest.json). The source is private.

## Install (Windows)

1. Install Python 3 (https://www.python.org/downloads/). Tick "Add python.exe to PATH".
2. Download violet-dial-assist.zip from the newest release: https://github.com/danieladickey/violet-dial-assist-releases/releases/latest
3. Unzip it to a folder of your own, for example %USERPROFILE%\Scripts\call-script
4. Double-click start.bat. The page opens at http://localhost:8766/. Only your own PC can reach it.
5. Your settings file is created on first start: %USERPROFILE%\.call-script\config.json
   Example: {"name": "Sam Lee", "callbacks": [{"label": "Direct callback", "number": "555-987-6543 x100"}]}
   Refresh the page after editing.
6. Company settings (company name, shared callback numbers, links, support contact) go in org.json next to server.py. Your company's IT department should set this file up for you. org.example.json shows the format.

## Updates

The server checks latest.json here when it starts, downloads a newer zip in the background (checked against its SHA-256), and installs it on the next start. You can also press "Install and restart" under the gear on the page. Updates never touch your config.json or org.json. To turn updates off, add "update_url": "off" to config.json.

## Your data

Notes stay on your PC in %USERPROFILE%\.call-script. Cleared calls are kept 48 hours. Nothing is sent anywhere except the update check.

## Report a bug or idea
Open an issue: https://github.com/danieladickey/violet-dial-assist-releases/issues/new/choose (needs a free GitHub account), or email danieladickey@gmail.com.

## AI agents

AGENTS.md (in the zip) tells AI agents how to read and fill the page.
