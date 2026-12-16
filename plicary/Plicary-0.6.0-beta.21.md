# Plicary 0.6.0 beta 21

The seventh beta of Plicary, a file manager for the Mac. It needs macOS 15 Sequoia or later, and runs natively on both Apple silicon and Intel Macs.

## New

- **Smart Folders:** save a search, and it searches again whenever you open it. It sits among your favorites. Finder's own Smart Folders (.savedSearch) open too.
- **Search, Filter and Go to Folder/File read what you type the same way:** `report 2026` for both words, `||` for either, `!draft` for without, quotes for the text as it is, and brackets. Try it in Settings › Find & Search › How Text Is Read.
- **Settings › Find & Search:** everything about finding things on one page, with a search scope that says whether hidden items and Library folders are looked in.
- **Go to Folder/File:** two groups, In the Typed Folder and Elsewhere, the most recently changed first; sizes, the typed letters marked, and recent searches.
- **Favorites Bar:** a folder's icon opens its subfolders, its name goes there. The folders in a group do the same. Drag a folder over a group to open it and drop the folder where it should go.
- **Actions menu for pictures and PDF files:** Rotate, Convert Image, Combine into One PDF, and Split PDF into Pages. You can change the menu in Settings › Toolbars & Menus.
- **Name Tag and Date in Item Name:** put a [tag] or a date into the names of the selected items, or take it out; pick the date from a calendar. Settings › Behavior has their patterns.
- **Batch Rename:** click a new name in the preview and edit it; the same edit is made in every name.
- **Remember Format:** a folder, with its subfolders if you like, keeps the way you last looked at it.
- **Files / Pages column:** how many pages a PDF or a document has, and what is at the top of a Zip file.
- **iPad and iPhone** connected by cable are listed under Devices; a click shows them in Finder.
- **Stars and signs on folder icons:** favorites have a star, shared folders their own mark, and folders you may not open a no-entry sign.
- **Column Appearance:** a Min and Max width for every column.
- **Settings:** each page's sections are listed under its name, and each page says whether it is your Custom or the Default, and since when.
- **Toolbars:** symbols in button labels (`{star.fill}`), Duplicate, and buttons left of the path for Filter, Find, Search and Go to.

## Better

- Files can be dropped on a folder's picture or icon in every view, and files from Photos, Mail and web pages can be dropped on lists and folders.
- Cloud folders show thumbnails of the files already downloaded to this Mac. Plicary still never downloads one by itself.
- The pointer shows that Plicary is waiting while it connects to a computer or a share.
- A folder you may not read is not gone into: the tab stays where it was and says why.
- The File Operations window stays above Plicary's other windows while it works.
- Copying items out of a folder opened in place asks whether to make its folders again.
- A link that leads to a folder opens under its own path.
- This Mac's virtual machines come first in Devices.
- Names you give to files and folders are stored the way other systems expect, so Korean and accented names stay whole on Windows and in the cloud.
- Filter: words apart must all match. For text with its space, write it in quotes.
- Show Package Contents is now Open as Folder, for packages and Zip files alike.

## Fixed

- Plicary no longer quits while copying when the File Operations window changes its size.
- A folder passed during a drag no longer opens after the pointer has left the list.
- New Folder with Selection offers today's date when nothing is selected.

## Good to know

Your settings, toolbars and favorites stay as they are. To see the new default toolbars, use Restore Default… in Settings › Toolbars & Menus; Save as Custom keeps yours first.

This beta works for 90 days from when it was built. In its last 7 days Plicary reminds you to update; after that it offers only the newer version. A newer beta comes through the updates. The Beta Terms are in Help › Beta Terms.

## Known issues

- An item in the iCloud Drive Trash that has no record of where it came from can't be put back from Plicary; put it back in Finder.
- A key that another app takes for itself as a system-wide shortcut never reaches Plicary.
- A search for an exact phrase may miss a file made moments ago, until Spotlight has indexed it fully.
- Plicary is in English only for now.

## Feedback

Tell us what works and what doesn't with Help › Send Feedback, or write to plicary@nacreous.dev. If Plicary quits unexpectedly, the crash report in `~/Library/Logs/DiagnosticReports` helps us find why.
