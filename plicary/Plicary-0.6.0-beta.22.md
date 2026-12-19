# Plicary 0.6.0 beta 22

The eighth beta of Plicary, a file manager for the Mac. It needs macOS 15 Sequoia or later, and runs natively on both Apple silicon and Intel Macs.

## New

- **Media, Photo and Video columns:** Dimensions, Long Edge, Aspect Ratio, Color Depth, Date Taken with its time zone, Camera Model; Image Quality, Lens, ISO, Aperture, Shutter Speed; Duration, Frame Rate, Video and Audio Codec, Video and Audio Bit Rate, Audio Channels, Audio Languages, Subtitle Languages. For pictures, MP4 and MOV movies, music, and MKV, WebM and MKA files. Sort and group by them, or put them in a Tile's lines.
- **What a picture or a movie says of itself in the Viewer Pane:** Info has a Media part under General.
- **Videos and Photos formats** come with the columns that suit them (Folder Format › Load Format). Yours stay as they are; Restore Default… in Settings › Folder Formats brings the new ones.
- **Version and Developer columns** for applications.
- **Extract** opens more archives: tar and its compressed kinds (tgz, tbz, txz), rar, 7z, alz and egg.
- **Manual Sort:** drag the items of a folder into an order of your own; the folder keeps it. Number Prefix then puts 01, 02, 03… before the names in that order.
- **Favorites:** give a favorite an icon of its own, and put symbols in its label (`{star.fill}`).
- **Files / Pages column:** pages of Word documents and slides of PowerPoint files.
- **Applications:** with Split Applications Folders on, System, User and a virtual machine's applications are folders of their own, in the Folder Tree and in the list; with it off, they are one list.

## Better

- Settings › Folder Formats: pick a group of fields on the left, type to filter the fields by name, and move them into the columns on the right.
- The menu of a column header has a submenu for each group of columns.
- The grey text beside the names in a list is a little darker and easier to read.
- Media values are remembered: a folder you come back to shows them at once, and files on a network share are read only once.

## Good to know

Your settings, toolbars and favorites stay as they are.

A file that is only in the cloud is never read for these columns: Plicary still downloads nothing by itself.

This beta works for 90 days from when it was built. In its last 7 days Plicary reminds you to update; after that it offers only the newer version. A newer beta comes through the updates. The Beta Terms are in Help › Beta Terms.

## Known issues

- An item in the iCloud Drive Trash that has no record of where it came from can't be put back from Plicary; put it back in Finder.
- A key that another app takes for itself as a system-wide shortcut never reaches Plicary.
- A search for an exact phrase may miss a file made moments ago, until Spotlight has indexed it fully.
- Password-protected rar, 7z, alz and egg archives are not opened.
- Plicary is in English only for now.

## Feedback

Tell us what works and what doesn't with Help › Send Feedback, or write to plicary@nacreous.dev. If Plicary quits unexpectedly, the crash report in `~/Library/Logs/DiagnosticReports` helps us find why.
