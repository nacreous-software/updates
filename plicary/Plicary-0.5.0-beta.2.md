# Plicary 0.5.0 beta 2

The second beta of Plicary, a file manager for the Mac. It needs macOS 15 Sequoia or later, and runs natively on both Apple silicon and Intel Macs.

## Changed keys

- **⌘I** opens Finder's Get Info window for the selected items. It showed the Viewer Pane's Info before.
- **⌥⌘I** shows or hides the Viewer Pane's Info, anywhere in the window. It opened Finder's Inspector before, which is gone.
- **⇧⌘P** shows or hides the Viewer Pane's Preview, no longer the whole pane.

A shortcut you changed yourself keeps its key.

## New

- **Info for several items:** select two or more and the Viewer Pane's Info is about all of them together: how many of each kind, their total size, where they are, their dates, tags and permissions. Locked and Hide Extension can be changed for all of them at once, with one Undo.
- **Viewer Pane:** Preview and Info are its two switches. It shows while one of them is on and closes when both are off.
- **Favorites Bar:** ⌘-drag a favorite to change its place in the bar.
- **Thumbnails and Tiles:** set their height, width and padding in Settings › File List. In the list, ⌘-scroll changes the height, and ⌘-scroll sideways the width. New settings start with smaller thumbnails and narrower tiles.

## Better

- Settings asks before it removes something that takes work to make again: a toolbar, a menu with items in it, several items at once, a saved folder format, or a shortcut of your own.
- The Settings window can't be made too narrow for the page it shows.
- Columns that size themselves are no wider than their titles need.

## For scripts

- `viewerPane` is gone from `pl.set` and `pl.settings`: use `viewerPreview` and `viewerInfo`. `viewerMode` can also be `"off"`.
- `pl.revealInFinder` has no `inspector` option any more.
- Your saved shortcuts, toolbars and menus are changed to the new names the first time this version opens.

## Good to know

This beta works for 90 days from when it was built. In its last 7 days Plicary reminds you to update; after that it offers only the newer version. A newer beta comes through the updates. The Beta Terms are in Help › Beta Terms.

## Known issues

- An item in the iCloud Drive Trash that has no record of where it came from can't be put back from Plicary; put it back in Finder.
- A key that another app takes for itself as a system-wide shortcut never reaches Plicary.
- Plicary is in English only for now.

## Feedback

Tell us what works and what doesn't with Help › Send Feedback, or write to plicary@nacreous.dev. If Plicary quits unexpectedly, the crash report in `~/Library/Logs/DiagnosticReports` helps us find why.
