# Frequently Asked Questions (FAQ)

## Playback & Connection

### No music is playing right now. What should I do?

Some players require additional configuration. Please check [here](#supported-music-players-configuration-guide).

## Window & Interaction

### How do I move and resize the window? I can't click on it.

If you cannot select or move the window, please ensure you have completed the following two actions:

- Disable `Click-through` in the `Advanced Settings` of `Lyrics Window Management`.

- Set the `Draggable Area` option to anything **_other than_** `None` in the `General` settings of `Lyrics Window Management`.

> Click-through ensures all mouse activity passes through the fixed window widgets, jumping directly to the underlying game or application - [Microsoft Learn](https://learn.microsoft.com/en-us/gaming/game-bar/guide/click-through)

Alternatively, you can skip the above steps and adjust the window position and size directly in the `General` settings of `Lyrics Window Management`. Please see the video clip below.
![](https://github.com/jayfunc/BetterLyrics/blob/dev/FAQ/PixPin_2025-10-25_09-08-47.gif?raw=true)

### I can't see any buttons / Is the bottom command bar hidden?

**Top and Bottom Command Bars:**
By default, the top and bottom command bars (playback control panel) automatically hide when the mouse moves out of their areas. Simply hover over these areas to show them again.

**Cannot summon the bottom panel:**
When the window is too small to display the panel, you can only show the playback control panel by hovering over the bottom of the lyrics window and clicking the white line, or by right-clicking inside the window directly.

![](https://github.com/jayfunc/BetterLyrics/blob/dev/FAQ/Snipaste_2025-08-22_14-50-16.png?raw=true)

## Lyrics Display

### Incorrect lyrics are displayed.

![](https://github.com/jayfunc/BetterLyrics/blob/dev/FAQ/image.png?raw=true)

Open the search panel to manually search for the correct lyrics.

### The lyrics keep moving back and forth (Timeline jumping).

![](https://github.com/jayfunc/BetterLyrics/blob/dev/FAQ/Snipaste_2025-08-22_14-59-53.png?raw=true)

Go to `Settings` > `Playback Source` > Disable `Lyrics Timeline Sync` or increase the `Lyrics Timeline Sync Threshold`.

## Mode & Appearance

### How do I add more modes?

If you are using this app for the first time, only the Standard Mode is added initially. To add more modes, follow these steps:

`Settings` -> `Lyrics Window Management` -> `+` -> `Your preferred mode`

![](https://github.com/jayfunc/BetterLyrics/blob/dev/FAQ/PixPin_2025-10-24_18-06-32.gif?raw=true)

### How do I switch modes?

You can switch modes by pressing the default shortcut `Ctrl + Alt + S` and selecting a mode displayed on the screen. (Press `Esc` to close the selection window)

![](https://github.com/jayfunc/BetterLyrics/blob/dev/FAQ/PixPin_2025-10-24_18-07-45.gif?raw=true)

## Data & Feedback

### Where are lyrics cached?

`%LocalAppData%\Packages\37412.BetterLyrics_rd1g0rsrrtxw8\LocalCache\lyrics`

### How do I report an issue? (Log location)

Please include software logs when reporting issues. The log location is as follows:
`%LocalAppData%\Packages\37412.BetterLyrics_rd1g0rsrrtxw8\LocalCache\logs`

# Supported Music Players (Configuration Guide)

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