# Tomato Clock

[中文说明](README.zh.md)

A minimal Pomodoro timer plugin for Obsidian.

## Features

- Sidebar panel with countdown, phase indicator, and session history
- Status bar display — see remaining time without leaving your note
- OS system notification and audio alert when a phase ends
- Work sessions are logged to a Markdown file (`Tomato Log.md` by default)
- After each work session, the log file opens automatically so you can record what you did and link to related notes using `[[wikilinks]]`
- Weekly bar chart and total session count in the sidebar

## Usage

Click the timer icon in the left ribbon to open the panel, or use the command palette (`Tomato: Start / Pause`). Notes must be written on the same line as the log entry, after the cursor.

## Settings

| Option | Default | Description |
|---|---|---|
| Work duration | 25 min | Length of each work session |
| Short break | 5 min | Break after each work session |
| Long break | 15 min | Break after a full set |
| Cycles per set | 4 | Work sessions before a long break |
| Auto-start next phase | On | Automatically begin the next session |
| Sound alert | On | Play a beep when a phase ends |
| OS notification | On | System notification for background use |
| Log file path | Tomato Log.md | Where completed sessions are recorded |

## Installation

Copy `main.js`, `manifest.json`, and `styles.css` from `obsidian-plugin/` into your vault's `.obsidian/plugins/tomato-clock/` folder, then enable the plugin in Obsidian settings.
