# Minecraft hearts theme

A custom theme for the taskbar widget. It shows the Claude Code 5-hour and weekly limits as two rows of five hearts, each with the percent left and the time to reset beside it.

The red hearts are the usage you have left. A pace marker compares that with the share of the window still to run:

- Green hearts are usage to spare: you've used less than an even pace would.
- Gold hearts are usage spent faster than an even pace.

## Install

1. Copy `theme-30428-1.json` and the `assets` folder into `%APPDATA%\ClaudeCodeUsageMonitor\themes`.
2. Restart the widget, then choose **Claude Code** under **Settings > Appearance > Active theme**.

Built for v2.25.3 at 100% display scaling. The text column is 84 px wide, so at 125% or 150% scaling the widest values, such as "100% • 23h 59m", end in "…".

## Credit

The heart sprites in `assets/` are Minecraft's heart icon, art by Mojang Studios. They aren't covered by this repository's MIT license.
