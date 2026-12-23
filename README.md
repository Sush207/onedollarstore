# Quiet Layouts

A macOS menu bar app that remembers where your windows go and puts them back when you switch monitors.

![Quiet Layouts opens from the split-window icon in the macOS menu bar. The Home preset is selected, and the monitor shows the restored layout.](assets/quiet-layouts-illustration.svg)

## Install

1. On Apple silicon, download and unzip [QuietLayouts.zip](https://raw.githubusercontent.com/Sushantpandita7/onedollarstore/main/QuietLayouts.zip), move **Quiet Layouts.app** to **Applications**, and open it. Quit any older copy first. This build is not notarized, so Gatekeeper may block it.
2. On macOS 27.3+, select **Setup: click here first → Open Settings** from the menu bar. In **System & App Protection Override**, add Quiet Layouts, pick **Choose Apps**, and set only the apps you want to arrange to **Always**. No system-wide override needed. On older macOS versions, use **Open Accessibility Settings…** instead.

## Use it

Arrange your open windows on each monitor setup, then choose **Save / Update Preset** and save **Work**, **Home**, or **Mac Only**. Repeat to update a preset.

Leave Quiet Layouts running to restore the matching preset automatically. Or trigger one yourself: **⌥⌘1** Work · **⌥⌘2** Home · **⌥⌘3** Mac Only.

Quiet Layouts restores open, visible windows. It doesn’t launch closed apps or rearrange windows on unfamiliar monitor setups automatically.
