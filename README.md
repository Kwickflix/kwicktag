<p align="center">
  <img src="screenshots/icon.png" width="128" alt="KwickTag">
</p>

<h1 align="center">KwickTag</h1>

<p align="center">Fix, fetch and tidy your audiobook, ebook and comic tags. Windows. Free.</p>

<p align="center">
  <a href="https://github.com/Kwickflix/kwicktag/releases/latest"><b>Download the latest version</b></a>
</p>

<p align="center">
<a href="#"><img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4?style=for-the-badge&logo=windows&logoColor=white&labelColor=2b2b2b"></a>
</p>

<p align="center">
<a href="https://github.com/Kwickflix/kwicktag/releases/latest"><img alt="Release date" src="https://img.shields.io/github/release-date/Kwickflix/kwicktag?style=for-the-badge&logo=github&logoColor=white&label=release%20date&labelColor=2b2b2b&color=D6A700"></a>
<a href="https://github.com/Kwickflix/kwicktag/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/Kwickflix/kwicktag?style=for-the-badge&logo=github&logoColor=white&label=release&labelColor=2b2b2b&color=1E7BD7"></a>
<a href="https://github.com/Kwickflix/kwicktag/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/Kwickflix/kwicktag/total?style=for-the-badge&logo=github&logoColor=white&label=downloads&labelColor=2b2b2b&color=1E7BD7"></a>
<a href="https://github.com/Kwickflix/kwicktag/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/Kwickflix/kwicktag?style=for-the-badge&logo=github&logoColor=white&label=stars&labelColor=2b2b2b&color=1E7BD7"></a>
</p>

<p align="center">
<a href="https://discord.gg/ruGAfxUmZ3"><img alt="Discord" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdiscord.com%2Fapi%2Fv10%2Finvites%2FruGAfxUmZ3%3Fwith_counts%3Dtrue&query=%24.approximate_member_count&suffix=%20members&style=for-the-badge&logo=discord&logoColor=white&label=discord&labelColor=2b2b2b&color=5865F2"></a>
<a href="https://t.me/+8ifZv6x0sgAzOWE5"><img alt="Telegram" src="https://img.shields.io/badge/telegram-join-26A5E4?style=for-the-badge&logo=telegram&logoColor=white&labelColor=2b2b2b"></a>
<a href="https://www.facebook.com/profile.php?id=61590978926218"><img alt="Facebook" src="https://img.shields.io/badge/facebook-follow-1877F2?style=for-the-badge&logo=facebook&logoColor=white&labelColor=2b2b2b"></a>
<a href="https://kwickflix.shop/index.php"><img alt="Website" src="https://img.shields.io/badge/website-kwickflix.shop-1E7BD7?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=2b2b2b"></a>
</p>

![KwickTag](screenshots/main.png)

## What It Does

- **Fixes tags** on MP3, M4B and M4A audiobooks without re-encoding anything. Title, author, narrator, series, cover, description, chapters - all of it.
- **Ebooks too.** A Books tab for EPUB files: edit the metadata and cover inside the file, fetch details from Goodreads, Hardcover, Google Books and Open Library, and export into the same tidy layout with an OPF beside each book. Kindle files (MOBI, AZW3) are read as they are, and the Convert tab turns them into EPUB.
- **Comics and manga too.** A Comics tab for CBZ and CBR files: the ComicInfo.xml inside the archive (what Komga, Kavita and ComicRack read) is edited in place, with series, volume number, writer, publisher, genres and the cover. The Convert tab turns a CBR into a CBZ.
- **Fetches metadata** from Audible, Podium, Soundbooth, GraphicAudio, Hardcover, Google Books and Open Library for audiobooks; from Goodreads, Hardcover, Google Books and Open Library for ebooks; and from MangaUpdates, AniList, MangaDex, MyAnimeList and Comic Vine for comics. You see the result before anything is written, and nothing is fetched unless you ask.
- **Real chapter names.** *Fetch Chapters* lists every edition that has a chapter list (Audible for audiobooks; Open Library and Audible for ebooks; Wikipedia and MangaDex for comics) and shows how many of your file's chapter breaks line up with each one. Keep your own breaks and take the names, or take the edition's chapters whole. Codes like `REDRISING0302P05` and bare numbers are gone: at the very least every chapter reads "Chapter 1", "Chapter 2"... and Fetch Metadata tidies chapters that way on its own.
- **See the chapters at a glance.** *View > Chapters* opens a box under the list with the highlighted book's chapters: start, length and name, with unsaved changes in blue.
- **Merges parts** into one file. Drop a folder of chapter files, set the book's details once, and get a single M4B or MP3 with chapters.
- **Exports a clean library**: `Author, First \ Title \ Title - Author.m4b` with the cover picture beside it. Ready for Audiobookshelf, Plex, Jellyfin or a plain folder. If a book is already there, skip it, add "(2)", or overwrite it. Exporting into the folder your library already lives in simply updates each book where it sits.
- **Handles books sold in parts** (GraphicAudio's "Red Rising (1 of 2)", "(2 of 2)"). Keep each part its own book, grouped under one row in the list, numbered 1 and 1.5 so Audiobookshelf can tell them apart, and exported into one folder with the studio's tag: `Brown, Pierce \ Red Rising [GraphicAudio] \ Red Rising (1 of 2)`. Make your own groups with a right-click.
- **Edits in bulk.** Select twenty books and change the author, series or genre on all of them at once.
- **Fixes the new Audible codec.** Files in xHE-AAC, which Audiobookshelf, browsers and most players cannot play, are converted to ordinary AAC as they export. Plain AAC and MP3 files are never re-encoded.

![Fetch Metadata](screenshots/metadata.png)

![Fetch Chapters](screenshots/chapters.png)

## Get Started

1. Download the zip from the [releases page](https://github.com/Kwickflix/kwicktag/releases/latest).
2. Unzip it anywhere. There is nothing to install.
3. Run `KwickTag.exe`. Windows may ask once whether to trust it, because the app is not signed.
4. Drop audiobook, ebook or comic files or folders onto the window.

Everything it needs, FFmpeg included, is inside the folder. There is nothing else to install.

## How to Use It

- **Drop files, then press Fetch Metadata.** Pick the right match, tick the fields you want, Apply. Move to the next book with Next.
- **Fetch Chapters** (beside Fetch Metadata) for real chapter names. Pick the edition that lines up best; *Use KwickTag Chapters* numbers them neatly instead.
- **Save Tags** writes your changes into the files where they are. Nothing moves.
- **Export** copies the books into the tidy folder layout, with the cover as a JPEG. Turn on *Delete Originals* if you want a move instead of a copy. The window shows every resulting path before anything is copied.
- **Merge tab.** Drop a book that comes as many files. It groups them, you set the details, press Merge Selected. Or tick *Merge Parts on Export* to do it as part of an export.
- **Convert tab.** Drop Kindle files or CBR comics, set the details, press Convert Selected. The EPUB appears on the Books tab, the CBZ on the Comics tab.
- **Double-click a cell** to edit it right there, or double-click the format or codec for the full editor: description, identifiers, chapters, cover.
- **Right-click the cover** in the side panel to search for other covers, import one, or remove it.
- **Right-click the column headers** to choose which columns you see. Drag a column edge and the columns to its right slide along. The arrow beside *Title* opens or closes every group at once.

![Export](screenshots/export.png)

## Your Folders, Your Way

Folder and file names come from patterns you set once in *Settings > Export*: author folder, book folder, file name, what to do with several authors, and whether studio editions get their tag on the folder. The Export window always shows the result before anything is copied.

![Settings](screenshots/settings.png)

## Safe by Design

KwickTag never rewrites audio. Every tag write goes to a copy first, is checked, and only then replaces the original. If anything goes wrong the original file is untouched. Originals are only deleted after an export, merge or conversion has been verified.

An M4B carries two chapter lists, one for most players and one for Apple's. KwickTag checks that they agree. If a file's lists are out of step (some other tools, and an older KwickTag, could leave them that way), it shows the good list and marks the book *Chapters repaired - Save to fix the file*. One Save puts both lists right.

## Questions or Problems

Open an [issue](https://github.com/Kwickflix/kwicktag/issues). If the app crashed, *Help > Open log folder* has a `kwicktag.log` that helps.

## Licence

KwickTag is free to download and use. The source code is not published.
