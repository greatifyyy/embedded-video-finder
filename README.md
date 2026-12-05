# embedded-video-finder
A lightweight JavaScript browser tool to detect embedded video sources and identify MP4, WebM, HLS (.m3u8), and DASH (.mpd) media formats on websites.
🎬 Embedded Video Finder V4

A lightweight JavaScript-based browser tool designed to detect embedded video sources on websites.

It helps users identify media URLs, recognize video formats, and inspect HLS playlists through a simple floating interface.

✨ Features

* Detect embedded video and audio sources.
* Identify MP4, WebM, HLS and DASH formats.
* Detect media URLs from network resources.
* Inspect HLS playlists.
* Identify available HLS quality variants.
* Copy detected media URLs.
* Save HLS playlists for inspection.
* Floating user-friendly interface.
* Automatic media scanning.

🛠️ Supported Formats

Format	Support
MP4	Detection
WebM	Detection
HLS (.m3u8)	Detection & Inspection
DASH (.mpd)	Detection
Blob / MSE	Identification

📦 Installation

1. Download or clone this repository.
2. Install a compatible userscript manager.
3. Create a new userscript.
4. Copy the JavaScript source code.
5. Save and open a webpage containing media you are authorized to access.
6. Click the 🎬 Videos button.

⚙️ How It Works

The script scans:

* HTML video and audio elements.
* Media source attributes.
* Browser performance resource entries.
* Embedded iframe sources.

It also provides basic HLS playlist inspection.

⚠️ Limitations

* Not every website exposes directly accessible media URLs.
* CORS restrictions may prevent playlist inspection.
* DRM-protected streams are not supported.
* Some dynamic streaming platforms may not work.
* Detection does not guarantee that a video can be downloaded.

🔐 Responsible Use

This project is intended for educational purposes, debugging, and inspecting media that users own or are authorized to access.

Respect copyright, website terms of service, and content access restrictions.

This tool does not provide DRM or paywall bypass functionality.

🚀 Version

Current Version: 4.0

👨‍💻 Developer

Built with JavaScript.

Contributions, suggestions, and feedback are welcome!