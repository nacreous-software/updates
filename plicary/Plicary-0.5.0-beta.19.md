# Plicary 0.5.0 beta 19

The fifth beta of Plicary, a file manager for the Mac. It needs macOS 15 Sequoia or later, and runs natively on both Apple silicon and Intel Macs.

## New

- **Colours of your own** (Settings › Appearance › Colour): the title bar, the window background (toolbar, Folder Tree and status bar), and the highlight of the active and the inactive list pane.
- **Lucide icons:** the icon picker has a Lucide tab with all its icons, for toolbar buttons, menus and the Folder Tree. The default toolbars use them.
- **Folder Tree, opening and closing:**
  - Collapse Except Path to Current Folders closes the open folders that don't lead to the folders in the File Lists, and hides the others beside the path.
  - Click a chevron with ⌘ to collapse the others, with ⇧⌘ to show all subfolders, with ⌥ to open or close everything below.
  - Folders open below a folder stay open when it is closed and opened again.
- **Folder Tree, long names:** a name cut short is drawn whole, faintly, to the left of its icon; and the tree scrolls sideways.
- **Devices:** the computers under Network are now Devices. Remove from Devices disconnects as well, and Forget Disconnected Devices clears the ones you're not connected to.
- **Favorites:** ⌃⌘T adds the folder to Favorites, or takes it out.
- **View › Load Default Window Layout** brings back the window layout Plicary came with.
- **Path bar:** drag a folder's name to a tab bar or the Favorites Bar.

## Better

- Page Up and Page Down move the selection.
- "/" in the Folder Tree opens Go to Folder/File in the active pane.
- Refresh is ⌥⌘R.
- Settings: each setting's button back to what Plicary came with is now Default; Save as Custom and Restore Custom have icons, and a Shift-click on Restore Default… skips the question.
- Settings › Folder Tree is rearranged, with Root Items first.
- The Hidden Files toolbar button shows an open or a closed eye.
- The light under the pointer stays with its item while the list changes.

## Fixed

- A double click on a coloured title bar zooms the window, as on any other.
- The Name Conflicts window draws its list while it scrolls.
- A device keeps the name it was connected with.

## Good to know

This beta works for 90 days from when it was built. In its last 7 days Plicary reminds you to update; after that it offers only the newer version. A newer beta comes through the updates. The Beta Terms are in Help › Beta Terms.

## Known issues

- An item in the iCloud Drive Trash that has no record of where it came from can't be put back from Plicary; put it back in Finder.
- A key that another app takes for itself as a system-wide shortcut never reaches Plicary.
- A search for an exact phrase may miss a file made moments ago, until Spotlight has indexed it fully.
- Plicary is in English only for now.

## Feedback

Tell us what works and what doesn't with Help › Send Feedback, or write to plicary@nacreous.dev. If Plicary quits unexpectedly, the crash report in `~/Library/Logs/DiagnosticReports` helps us find why.
