# Plicary 0.5.0 beta 20

The sixth beta of Plicary, a file manager for the Mac. It needs macOS 15 Sequoia or later, and runs natively on both Apple silicon and Intel Macs.

## New

- **Rename one file after another:** while a name is edited, ↑ or ↓ takes the name and goes on to the item above or below. The list keeps its order until you finish, then sorts.
- **Viewer Pane:** Info stands above Preview. A picture fills the pane's width, a document shows its first page, and a long one scrolls with the pane. A checkered background shows where a white picture ends. A film or a sound waits for its play button.
- **Go to Folder/File:** each row shows when the item was modified and its cloud status; a path is shortened by the Folder Tree's root items, with their icons.
- **Nothing selected:** Reveal in Finder, Quick Look, Share, Copy Path and Open With act on the folder the list shows.
- **Favorites** (Settings › Favorites): Organize puts the selected favorites the way their folders are. Add and Choose… offer Plicary's own lists (Drives, Cloud, Devices, Applications, Utilities). ⌘Delete, ⌘↑ and ⌘↓ work in the list.
- **Cloud services, a name of your own:** Set and Use Alias Name… in the Folder Tree and the Cloud list; the name shows in tabs and the path bar too.
- **Folder Tree:** a Reveal Favorite Folders button after a folder's name; the eject mark also disconnects a device; a Device's menu has Add to Favorites.
- **Save Current Window Layout:** Expanded State keeps only what is open in the Folder Tree.
- **Toolbars:** Toolbar Border, one setting for all toolbars.
- **A notification** when a copy or move of 10 seconds or more ends while another app is in front (Settings › Behavior › File Operations).
- **Scripts:** `pl.copy({ ifExists })` settles name conflicts without the window; `pl.go({ path })` takes Plicary's own lists.

## Better

- Esc in a list whose Filter or Search bar is open goes to the bar's field, with its text selected.
- A folder renamed in a list has its new name in the Folder Tree at once.
- The name of a file not downloaded from the cloud is grey.
- A name being edited has a white field in every list type.
- A disk in use is tried again when ejected, then offered Force Eject.
- A path bar folder's icon can be dragged to a tab or the Favorites Bar.
- A script that changes the selection acts on the new selection in its later commands.
- A column of a Detail list is never narrower than 24 pt.

## Fixed

- Settings › Favorites › Add › Folder… no longer hangs when the active tab shows one of Plicary's lists.

## Good to know

This beta works for 90 days from when it was built. In its last 7 days Plicary reminds you to update; after that it offers only the newer version. A newer beta comes through the updates. The Beta Terms are in Help › Beta Terms.

## Known issues

- An item in the iCloud Drive Trash that has no record of where it came from can't be put back from Plicary; put it back in Finder.
- A key that another app takes for itself as a system-wide shortcut never reaches Plicary.
- A search for an exact phrase may miss a file made moments ago, until Spotlight has indexed it fully.
- Plicary is in English only for now.

## Feedback

Tell us what works and what doesn't with Help › Send Feedback, or write to plicary@nacreous.dev. If Plicary quits unexpectedly, the crash report in `~/Library/Logs/DiagnosticReports` helps us find why.
