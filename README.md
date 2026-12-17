# SRXMDL – SiriusXM Monitor

![SRXMDL](https://raw.githubusercontent.com/ZynthZWorkZ/SRXMDL/refs/heads/main/Githubimages/main.png)

A Windows app for capturing podcasts, music, artist stations, and live channels from SiriusXM.

The player is the real SiriusXM website, embedded in the window. Sign in there the same way you would in a browser. An older login button is still in the app as a backup and will be removed later. You can ignore it.

## Prerequisites

- An active SiriusXM subscription
- [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) (already installed on most Windows 10 and 11 PCs)
- [ffmpeg](https://ffmpeg.org/download.html) for playback, recording, and conversion
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) for podcast and video downloads
- [pycryptodomex](https://pypi.org/project/pycryptodomex/) (optional). yt-dlp downloads AES-protected `.m3u8` streams faster when this is installed:

```bash
python -m pip install pycryptodomex
```

Building from source also needs the [.NET 10 SDK](https://dotnet.microsoft.com/download). The downloadable release does not.

## Download the app

Install ffmpeg and yt-dlp, then download the latest release and run it. WebView2 is only needed if the player does not open.

## Build from source

### 1. Install the .NET 10 SDK

Download the [.NET SDK for Windows](https://dotnet.microsoft.com/download), then confirm it is on your PATH:

```bash
dotnet --version
```

### 2. Install the WebView2 Runtime

Skip this if the player already loads. Otherwise install the [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).

### 3. Install yt-dlp

- Download `yt-dlp.exe` from the [yt-dlp releases](https://github.com/yt-dlp/yt-dlp/releases) and place it on your PATH, or
- Install it with pip:

```bash
pip install yt-dlp
```

### 4. Install ffmpeg

- Download a Windows build from [ffmpeg.org](https://ffmpeg.org/download.html), or
- Install it with winget:

```bash
winget install ffmpeg
```

### 5. Run it

```bash
dotnet run
```

To compile without launching:

```bash
dotnet build
```

## Usage

1. Open the app and sign in inside the player on the left.
2. Click **Start Monitoring**. From there, playback is captured into the list on the right: artist stations, podcasts, and live channels.
3. Each captured stream has its own actions. If a row is missing the title or artist you see in the player, use **Apply Now Playing metadata** (the 🎶 button) on that row.
4. Open the **LIVE** tab while a live channel is playing. It shows what already played and what is coming up, so you have a history for that channel.
5. Open the **Local** tab to start the proxy, change the port, open the web player, and copy the stream URL. A captured live channel can be played from that local page. The page layout is still being cleaned up.

Once you are signed in, that is the whole loop. If something breaks, [open an issue](https://github.com/ZynthZWorkZ/SRXMDL/issues) and include what you were playing. Please keep supporting SiriusXM with your subscription.
