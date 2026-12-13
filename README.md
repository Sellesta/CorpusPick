# CorpusPick

A local utility designed to assist in preparing a document catalog, functioning alongside Windows Explorer. CorpusPick preserves file provenance, flattens directory structures, identifies exact duplicates, provides statistics, and offers a quick preview of the selected file in a side panel.

## Getting Started

Requires Windows and Python 3.10+ (with Tcl/Tk). Install dependencies by running: `python -m pip install -r requirements.txt`. Then, open `Start-CorpusPick.cmd`; upon the first launch, it will automatically set up a local Office renderer. This process requires an internet connection to download 356 MiB of data, which will occupy approximately 1.5 GiB of disk space once extracted. Subsequent launches will not trigger a re-download. If the setup fails, the application will still open, providing previews for supported file formats. Running `python -m corpuspick` directly will skip the renderer setup.

## Restoring a Directory Structure from a Backup

1. Before opening the backup, check the **"Backup: open as-is"** box. Click **"Open Directory"** and select the backup folder containing the original subdirectories.
2. Click **"Save CSV"** and choose a destination file located *outside* the document catalog. The program will calculate SHA-256 hashes for the files and record the directory structure, including empty folders. In "Backup" mode, features such as unlocking files, moving/deleting items, and launching Word are disabled; the program does not modify file contents, `Zone.Identifier` metadata, or the directory structure. Analysis data is stored exclusively in an external user-defined directory.
3. Uncheck the "Backup" option before opening your working (flattened) catalog. In standard mode, the "Unlock" feature automatically removes the "downloaded from the internet" flag from files. Do not use standard mode for a backup that must remain unaltered. 4. Click **"Load CSV"**. Files are matched based on their SHA-256 hash and size; therefore, their current filenames and directory nesting may differ from the originals.
5. The **"Original Path / Variants"** column displays the original folder locations. You can search by folder name, select rows to view statistics, or delete the selected files. Note that any actions performed apply to the files' *current* locations, while the paths from the CSV serve solely as metadata regarding their origin.

If a single SHA-256 hash appears in multiple original folders, it is impossible to definitively determine the origin of a specific byte-for-byte copy. In such cases, **all possible original paths** are displayed. The program does not assign a folder arbitrarily. If a SHA-256 hash cannot be calculated, or if the file content has changed since the backup was created, no match is reported.

The CSV file includes a header, uses a semicolon (`;`) as a delimiter, and is encoded in UTF-8 with a BOM (Byte Order Mark). The fields are: schema version, item type (file/directory), current relative path, original relative path, file size, SHA-256 hash, and a list of potential original paths. This is not a generic CSV file from an external tool; formula markers are escaped upon saving and restored upon loading. Since the CSV contains sensitive filenames and paths, do not publish it to Git.

## Moving, Stopping, and Saving

The **"Move to Root"** function operates on the entire directory, regardless of any current selections or filters. If filename conflicts occur, suffixes are added to prevent overwriting. Empty folders can be removed separately.

The structure CSV is automatically saved **before the first move operation** and is updated once the process is complete or stopped; it is stored at: `%LOCALAPPDATA%\CorpusPick\<identifier>.structure.csv`. The exact file path is displayed upon completion of the operation. If the CSV cannot be saved, the move process will not begin. To save the structure to a custom location or create a portable copy, use the **"Save CSV"** option. Source folders remain in the CSV file and the session even after a physical realignment.

**"Stop" / Esc** pauses the operation and saves your progress. To resume the transfer, click the **"Move to Root"** button again; to continue counting, click **"Statistics."** This state is preserved even after restarting the application.

Hashing can be interrupted between read blocks, and file transfers can be interrupted between individual files. The "Statistics" function can interrupt the current processing task. Word/COM is not launched; an accurate count of Writer documents is performed via an isolated instance of LibreOffice. Note that slow system calls—such as those involving disk I/O or cloud storage providers—cannot be forcibly interrupted. If you attempt to close a window while an operation is in progress, the application will first prompt you to stop the task.

## Interface and Selection

- A file number appears to the left of each filename. Use **Ctrl** or **Shift** to select multiple rows, **Ctrl+A** to select all visible items, or **Esc** to clear the selection (when no operation is running).
- The **Pages / Images / Tables** columns are always visible. "Attachments" are no longer counted.
- The **"Statistics"** feature offers both a quick count and a precise, detailed count for DOC, DOCX, and RTF files using LibreOffice.
- You can sort by any column header; clicking a header again toggles the sort direction. Numeric values ​​are sorted numerically.
- If no items are selected, the summary at the bottom reflects the entire directory. If items are selected, the summary applies only to the selected files. To return to the total for the entire directory, simply clear your selection. Applying a filter does not change the overall total.
- Pressing **Enter**, double-clicking, or right-clicking and selecting **"Show in Explorer"** will display the selected files in Windows Explorer. For each folder containing selected items, a separate Explorer window will open. To prevent overloading Explorer, there is a limit on the number of folders and files that can be opened in a single operation. Explorer is invoked in a separate background thread so that a frozen Shell does not block the CorpusPick window. Within Explorer, you can cut the entire selected group and paste it into the desired directory.
