# Obsidian ribbon icon → batch EPUB **and** PDF conversion

Trigger `pepub.py` **and** `pepdf.py` against the same source folder from a single Obsidian ribbon icon. The source folder may contain a mix of `.epub` and `.pdf` files — each script handles its own file type and ignores the rest.

## Prerequisites

```
<vault>/_system/tools/pepub.py
<vault>/_system/tools/pepdf.py
<vault>/_system/tools/convert_all.py
```

Open `convert_all.py` and set the proper paths (use slashes or backslashes).

## 1. Install the plugins

Same as the EPUB-only setup — enable **Shell commands** and **Commander** from Community plugins.

## 2. Configure the Shell command

**Settings → Shell commands → New shell command**.

```
python "{{vault_path}}/_system/tools/convert_all.py"
```

On that command's row:

- Set an **alias**, e.g. `Convert EPUBs + PDFs`.
- **Output channel** for stdout and stderr: `Notification balloon` (or `Modal` if you want to see the full log — recommended while tuning).

Advantages: cleaner Shell command, trivially extendable (add more formats later), output path derived from the script's location so moving the vault doesn't break it.

## 3. Add the ribbon icon

**Settings → Commander → Left Ribbon → Add command** → pick `Shell commands: Execute: Convert EPUBs + PDFs`, choose an icon (e.g. `library`, `book-copy`, `folder-down`), rename for the hover label.

## Tips

- **Mixed folder, clean output**: because both scripts write to the same base dir, an EPUB and a PDF with the same filename stem would collide. Rename one before conversion if that happens.
- **Overwrite variant**: duplicate the Shell command and append `--overwrite` to both calls for a forced-rerun icon.