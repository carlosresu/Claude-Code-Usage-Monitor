# Minecraft hearts theme

A custom theme for the taskbar widget. It shows the Claude Code 5-hour and weekly limits as two rows of five hearts, each with the percent left and the time to reset beside it. With a second Claude Code account it shows both, side by side.

The red hearts are the usage you have left. A pace marker compares that with the share of the window still to run:

- Green hearts are usage to spare: you've used less than an even pace would.
- Gold hearts are usage spent faster than an even pace.

## Two accounts

The left column always shows the account with the ID `default`, whichever account is set as the default. The right column shows `account_1`, the first account you add under **Settings > Providers > Accounts**. A divider separates them, and the widget grows from 154 to 310 px wide.

The right column and its divider appear only while `account_1` exists. Without it, the widget is the single column it always was.

To show other accounts, replace `accounts.claude.default.` and `accounts.claude.account_1.` in `theme-30428-1.json` with your account IDs. Settings shows each account's ID as "Theme binding: accounts.claude.<id>". The tray icon still follows the default account.

## Install

1. Copy `theme-30428-1.json` and the `assets` folder into `%APPDATA%\ClaudeCodeUsageMonitor\themes`.
2. Restart the widget, then choose **Claude Code** under **Settings > Appearance > Active theme**.

Built for v2.25.3 at 100% display scaling. The text column is 84 px wide, so at 125% or 150% scaling the widest values, such as "100% • 23h 59m", end in "…".

## Credit

The heart sprites in `assets/` are Minecraft's heart icon, art by Mojang Studios. They aren't covered by this repository's MIT license.
