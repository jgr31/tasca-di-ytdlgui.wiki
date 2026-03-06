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

# 🚀 INSTALLATION AND GETTING STARTED

Setting up the environment requires **three steps**.

## 1. Prerequisites (Dependencies)

Before running the application, make sure the following components are installed on your system:
- **Java Runtime Environment** (JRE / JDK 17 or higher).
- **yt-dlp** — the download engine. Download the executable (.exe for Windows) from its [official repository](https://github.com/yt-dlp/yt-dlp.git).
- **FFmpeg** — required for format conversion and for merging high‑quality audio and video tracks. You can download it from [ffmpeg.org](https://www.ffmpeg.org/).

> [!TIP]
> It is recommended to store `yt-dlp.exe` and `ffmpeg.exe` in a dedicated folder (for example: `C:\Tools\ytdlp\`) so you can easily locate them in the next step.

## 2. Environment Setup

Since the project is executed from an IDE (such as NetBeans, IntelliJ, or Eclipse), follow these steps:

- **Cloning** — Follow the instructions in the `README.md` to download the source code.
- **Dependencies** — The project uses the Jackson library for JSON handling. Make sure all dependencies are correctly downloaded.
- **Execution** — Run the main class `MainFrame.java` to start the application.

## 3. Initial Setup (Preferences Panel)

When opening the application for the first time, you must specify where the download engines are located. 

- Go to **Edit > Preferences**.
- In the **Preferences Panel**, use the *Browse* buttons to locate the following files:
  - **yt-dlp Path:** Select the `yt-dlp.exe` file.
  - **FFmpeg Path:** Select the `ffmpeg.exe` file.
- **Download Folder:** By default, the application uses your user’s *Downloads* folder, but you can change it here.  
- *(Optional)* **Network Settings:** If you want to limit download speed, enable the **Limit Speed** checkbox and enter the value in KB/s.

Click **Save** to apply the changes.

> [!CAUTION]
> Without correctly configuring the paths to **yt-dlp** and **ffmpeg** in this panel, the application cannot guarantee that downloads will be processed properly.

## 🔐 LOGIN AND AUTHENTICATION

To access the application, you must log in. The system uses a JWT‑based authentication model that ensures secure communication with the Azure API on every request.

### 1. System Access
When the application starts, the Login Panel will appear. Enter the credentials:

- **Email** 
- **Password**

### 2. “Remember Me” Function

The application includes a component called **RememberHelper**, designed to improve the user experience.

- **How it works:** If you check the **“Remember me”** option, the application will securely store your email and session token in a local file named `.ytdlgui_token` located in your user folder.

- **Benefit:** The next time you open the application, you won’t need to re‑enter your credentials; you will be taken directly to the main panel.







