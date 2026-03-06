# 📖 INTRODUCTION

**YTDL-GUI** is a Java-based application designed to simplify multimedia downloading.  
It serves as a graphical interface for the download engine [yt-dlp](https://github.com/yt-dlp/yt-dlp.git), allowing users to download media in multiple formats (MP3, MP4, WAV, etc.) — all without ads.

With the `MediaPollingComponent`, and after a successful authentication, the session token is stored and the application synchronizes in real time with a REST API hosted on Microsoft Azure. This monitoring system enables the library to update automatically when new media is available in the cloud.

## 💾 MAIN FEATURES

- **Multimedia Downloading** — Supports downloading various file types, including MP3, MP4, and WAV.
- **Media Library** — Includes a searchable filter for quick access to stored content.
- **Cloud Synchronization** — Uses Listeners and the `MediaPollingComponent` to communicate with a REST API. Media updates automatically.
- **Preferences Panel** — Allows customization of file paths to optimize tool usage.
- **Error Management** — Automatically generates a report whenever an issue occurs, helping identify what went wrong.
- **User Interface (UX)** — Built with Java Swing.





