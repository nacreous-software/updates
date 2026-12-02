# Plicary 0.5.0 beta 1

The first beta of Plicary, a file manager for the Mac. Thank you for trying it.

Plicary needs macOS 15 Sequoia or later, and runs natively on both Apple silicon and Intel Macs.

## What's in it

- **Folder Tree** beside the lists: Home, Desktop, Documents, Downloads, Applications, Favorites, cloud services, drives and network computers, arranged the way you like in Settings › Folder Tree.
- **Two panes and tabs:** side by side or one above the other, each pane with its own tabs. Save a window layout and go back to it with View › Load Saved Window Layout.
- **Folder Formats:** each folder, each kind of folder, or a pattern of folders (`*`, `?` and `**`) keeps its own columns, sort order (with a second key), grouping and item shape.
- **Listing Types:** Normal, Nested, Mixed and Flat, to open folders in place or list everything below a folder at once.
- **Applications and Utilities:** every app on your Mac in one list, as in Finder's Go menu (⇧⌘A, ⇧⌘U).
- **File operations you can follow:** long copies and moves show their progress in the File Operations window and can be stopped; when names clash, you choose what to keep. Most changes can be undone with ⌘Z.
- **Paste anything:** a picture or text on the clipboard (Copy Image in Mail, a copied screenshot, copied text) pastes into a folder as a new file.
- **Network and cloud:** connect to servers and browse their shares; iCloud Drive, OneDrive and other cloud folders show what's downloaded and download on demand.
- **Viewer Pane** with a preview and information about the selected file.
- **Yours to change:** toolbars (their buttons, size, spacing and colours), right-click menus and keyboard shortcuts, each command a line of JavaScript; the title bar's colour, the font and how dates are written.

## Before you start

The first time it opens, Plicary shows a Permissions window explaining what macOS will ask for: Full Disk Access (the one you turn on yourself, in System Settings), Files and Folders, Automation for Finder, and Local Network. You can open it again with Help › Permissions Guide.

Plicary updates itself: it checks for new versions, downloads and installs them. You can change that in Settings › System › Updates.

This beta works for 90 days from when it was built. In its last 7 days Plicary reminds you to update; after that it offers only the newer version. A newer beta comes through the updates. The Beta Terms are in Help › Beta Terms.

## Known issues

- An item in the iCloud Drive Trash that has no record of where it came from can't be put back from Plicary; put it back in Finder.
- A key that another app takes for itself as a system-wide shortcut never reaches Plicary.
- Plicary is in English only for now.

## Feedback

Tell us what works and what doesn't with Help › Send Feedback, or write to plicary@nacreous.dev. If Plicary quits unexpectedly, the crash report in `~/Library/Logs/DiagnosticReports` helps us find why.
