# ❓ Frequently Asked Questions (FAQ)

## 🎵 Playback & Connection

### 🤔 Shows no music is playing

Some players require additional configuration. Please check [here](#supported-music-players-configuration-guide).

## 🪟 Window & Interaction

### 🤔 How do I move and resize the window?

If you cannot select or move the window, please ensure you have completed the following two actions:
- Disable `Click-through` in the `Advanced Settings` of `Lyrics Window Management`.
- Set the `Draggable Area` option to anything **_other than_** `None` in the `General` settings of `Lyrics Window Management`.

> Click-through ensures all mouse activity passes through the fixed window widgets, jumping directly to the underlying game or application - [Microsoft Learn](https://learn.microsoft.com/en-us/gaming/game-bar/guide/click-through)

Alternatively, skip the above steps and adjust the window position and size directly by going to `Settings` -> `Lyrics Window Management` -> `General` -> `Window Bounds`.

### 🤔 I can't see any buttons / Is the bottom command bar hidden?

**Top and Bottom Command Bars:**
By default, the top and bottom command bars (playback control panel) automatically hide when the mouse moves out of their areas. Simply hover over these areas to show them again.

**Cannot summon the bottom panel:**
When the window is too small to display the panel, you can only show the playback control panel by hovering over the bottom of the lyrics window and clicking the white line, or by right-clicking inside the window directly.

## 📃 Lyrics Display

### 🤔 Incorrect lyrics are displayed (Match error)

Open the lyrics search window to manually search for the correct lyrics.

The lyrics search window can be opened in one of the following ways:
- Move the mouse to the bottom area of the window until the bottom control bar appears, then click the magnifying glass icon (🔍) on the bottom right to open the lyrics search window.
- Right-click the software icon in the system tray and select "Open Lyrics Window".

### 🤔 The lyrics keep moving back and forth (Timeline jumping)

Go to `Settings` > `Playback Source` > Disable `Lyrics Timeline Sync` or increase the `Lyrics Timeline Sync Threshold`.

### 🤔 How do I setup local lyrics source?

**Step 1: Add Folder**
Go to `Settings` -> `Media Library`, click the `Add` button, add the folder where you store your lyrics (or music files with embedded lyrics), and ensure the switch on the right is **"On"**.

**Step 2: Prepare Files**
The software supports two methods:

1.  **External Lyrics Files (.lrc/.eslrc/.ttml)**
    When comparing, the software **does not distinguish word order** and **automatically ignores punctuation**.
    * **Recommended Naming:** `Artist - Title.lrc`
    * **Also Supported:** `Title Artist.lrc`
    * **Also Supported:** `Title (Live) - Artist.lrc`
    * *Example: When playing "Love Story" by Taylor Swift, the file name `love_story_taylor_swift.lrc` can also be accurately identified.*

2.  **Embedded Lyrics**
    If your local music files (.mp3/.flac, etc.) already have lyrics written in their tags, the software will automatically read them.

> Recommended ways to check music file tag information:
> - [Music Tag](https://www.cnblogs.com/vinlxc/p/11347744.html): Browse local song meta information
> - If **Step 1: Add Folder** is completed, you can go to the `Music Library` in BetterLyrics, click the three dots icon (···) on the right side of the music item to show the parsed meta information (which may differ from the actual information).

> To ensure successful matching for **Embedded Lyrics**, the following tools are recommended:
> - [Music Tag](https://www.cnblogs.com/vinlxc/p/11347744.html): Batch write **all meta information** into local music file tags
> - [LDDC](https://github.com/chenmozhijin/LDDC): Batch write **verbatim lyrics** into local music file tags

## 🎨 Mode & Appearance

### 🤔 How do I add more modes?

The software has initially added all preset modes for you.

You can import window state files shared by others: Go to `Settings` -> `Lyrics Window Management` -> Import (Down arrow icon) -> Select the file to import (`.json` format).

> To export the window state, right-click on the window state and select `Export`.

### 🤔 How do I switch modes?

You can switch modes by pressing the default shortcut `Ctrl + Alt + S` and selecting a mode displayed on the screen. (Press `Esc` to close the selection window)

## 📂 Data & Feedback

### 🤔 Where are lyrics cached?

`%LocalAppData%\Packages\37412.BetterLyrics_rd1g0rsrrtxw8\LocalCache\lyrics`

### 🤔 How do I report an issue? (Log location)

Please include software logs when reporting issues. The log location is as follows:
`%LocalAppData%\Packages\37412.BetterLyrics_rd1g0rsrrtxw8\LocalCache\logs`

# Supported Music Players (Configuration Guide)

Usage: Find your music player and install the `plugin` listed in the table.

| Music Player | Plugin | Notes |
| :--- | :--- | :--- |
| [AIMP](https://www.aimp.ru) | [Plugin](https://www.aimp.ru/?do=catalog&rec_id=1097) | - |
| [AMLL Player](https://github.com/Steve-xmh/applemusic-like-lyrics/blob/full-refractor/packages/player/README.md) | - | - |
| [Apple Music](https://music.apple.com) | - | - |
| [BetterLyrics](https://github.com/jayfunc/BetterLyrics) | - | - |
| [foobar2000](https://www.foobar2000.org/windows) | [Plugin](https://github.com/dumbie/foo_mediacontrol) | Timeline issues |
| [Google Chrome](https://www.google.com/chrome) | - | - |
| [HyPlayer](https://github.com/HyPlayer/HyPlayer) | - | - |
| [iTunes](https://apps.microsoft.com/detail/9pb2mz1zmb1s) | [Plugin](https://github.com/thewizrd/iTunes-SMTC) | - |
| [Kugou Music](https://www.kugou.com) | - | ![](https://github.com/jayfunc/BetterLyrics/blob/dev/FAQ/Snipaste_2025-11-01_12-51-44.png?raw=true) Timeline issues |
| [Listen 1](https://listen1.github.io/listen1) | - | - |
| [LX Music](https://github.com/lyswhut/lx-music-desktop) | - | In LX Music settings "Open API", check "Enable Open API Service";<br>In BetterLyrics settings under the "Playback Source" section, enter the LX Music server address in "LX Music Server". |
| [Microsoft Edge](https://www.microsoft.com/edge) | - | - |
| [MoeKoe Music](https://github.com/MoeKoeMusic/MoeKoeMusic) | - | - |
| [MusicBee](https://getmusicbee.com) | [Plugin](https://github.com/HenryPDT/mb_MediaControl) | - |
| [PlanetMusic](https://apps.microsoft.com/detail/9nt5122pwqb8) | - | - |
| [PotPlayer](https://potplayer.daum.net) | - | - |
| [QQ Music](https://y.qq.com) | - | Ensure you are using a newer version and enable "Show System Media Transport Controls (SMTC)" in QQ Music settings. |
| [Salt Player for Windows](https://moriafly.com/program/spw.html) | - | - |
| [Spotify](https://open.spotify.com) | - | - |
| [Netease Cloud Music](https://music.163.com) | [BetterNCM](https://microblock.cc/betterncm) <br> [InfLink-rs](https://github.com/apoint123/inflink-rs) | ![](https://github.com/jayfunc/BetterLyrics/blob/dev/FAQ/Snipaste_2025-11-01_19-25-56.png?raw=true) |
| [Windows Media Player](https://apps.microsoft.com/detail/9wzdncrfj3pt) | - | - |
| - | - | - |

# Lyrics Source Configuration

## Apple Music

- Open the [Apple Music website](https://music.apple.com/) and the Developer Tools window.
- Log in to your account.
- Refresh the page.
- Return to the Developer Tools window, select `Fetch/XHR`, choose a request, find the `media-user-token` header in the Request Headers, and copy its value.
- Open BetterLyrics and go to `Playback Source` settings.
- Enter the copied value into the `Apple Music media-user-token` setting and click the accept icon on the right.