# 📖 INTRODUCTION

**YTDL-GUI** is a Java-based application designed to simplify multimedia downloading.  
It serves as a graphical interface for the download engine [yt-dlp](https://github.com/yt-dlp/yt-dlp.git), allowing users to download media in multiple formats (MP3, MP4, WAV, etc.) — all without ads.

With the `MediaPollingComponent`, and after a successful authentication, the session token is stored and the application synchronizes in real time with a REST API hosted on Microsoft Azure. This monitoring system enables the library to update automatically when new media is available in the cloud.

## 💾 FEATURES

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
- **Execution** — Run the main class `Ytdlgui.java` to start the application.

## 3. Initial Setup (Preferences Panel)

<img width="786" height="393" alt="image" src="https://github.com/user-attachments/assets/ebe65ed3-dd10-4f05-ab86-285b1cbceb8b" />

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

<img width="307" height="315" alt="image" src="https://github.com/user-attachments/assets/44f4d37a-90aa-4fb8-a0cf-bbac14109797" />


### 1. System Access
When the application starts, the Login Panel will appear. Enter the credentials:

- **Email** 
- **Password**

### 2. “Remember Me” Function

The application includes a component called **RememberHelper**, designed to improve the user experience.

- **How it works:** If you check the **“Remember me”** option, the application will securely store your email and session token in a local file named `.ytdlgui_token` located in your user folder.

- **Benefit:** The next time you open the application, you won’t need to re‑enter your username.

### 3. Post‑Login Flow (Synchronization)

- **Token Validation:** The `ApiClient` sends your credentials to Microsoft Azure for verification.
- **Polling Activation:** Once the login is successful, the system transfers the token to the `MediaPollingComponent`.
- **Monitoring Start:** At this point, the “Library” and “Downloader” menus become unlocked, and the application begins checking for new cloud files every 10 seconds (default interval).

### 4. Logging Out

<img width="150" height="94" alt="image" src="https://github.com/user-attachments/assets/6d45041e-d021-4561-af09-46c3163e3b4d" />


If you want to switch accounts or simply clear your stored login data:

- Go to **File > Logout**.

The system will call `RememberHelper.clear()` to remove the stored token from disk and safely return you to the login screen.

---

> [!NOTE]  
> If you experience connection errors during login, check the **Troubleshooting** section to ensure your firewall is not blocking requests to `azurewebsites.net`.

# 🚀 MAIN FEATURES

Once authenticated, you will access to the main panel.  
YTDL‑GUI organizes its tools into two areas to streamline the workflow.

---

### 1. Download Panel (Downloader)

<img width="786" height="393" alt="image" src="https://github.com/user-attachments/assets/bfc101a0-90b2-497b-80e0-230afcc2e16c" />

This is the main screen you will see after logging in. It allows you to obtain multimedia content easily.

- **URL Input:** Paste the YouTube link into the top field. The application will automatically validate the format.
- **Format Selection:** You can choose between:
  - **MP4:** Downloads the full video with the best available quality.
  - **MP3 / WAV:** Extracts audio only.
- **Audio‑Only Mode:** A quick option to force audio‑only downloads regardless of the original format.
- **Real‑Time Log:** At the bottom, a console displays exactly what `yt-dlp` is doing and the progress of the download.

> [!TIP]  
> If the download does not seem to progress, check in **Preferences** that the path to the `yt-dlp` executable is correct.

---

### 2. Media Library

<img width="786" height="393" alt="image" src="https://github.com/user-attachments/assets/5c0fd9a7-684c-43eb-9097-21dd4922821d" />

Accessible from **View > Library**, this is the management center for your locally downloaded files.

- **Detailed View:** You will see a table showing the file name, size (MB), MIME type, and download date.
- **Search & Filtering:** Use the search bar to find specific files by name or filter by categories (Music, Videos, etc.).
- **File Management:**
  - **Delete:** You can remove files directly from the application. This will delete the entry from the table and, optionally, the physical file from disk.
- **Counter:** At the bottom, you will always see the total number of stored items.

---

### Extra: Real‑Time Synchronization (Cloud Sync)

This is the feature managed by the `MediaPollingComponent`.

- **Automatic Monitoring:** Every 10 seconds (configurable), the application checks the Azure API to see if new content has been uploaded by you or other users.
- **Notifications:** If new files are detected on the DI Media NET server, the library will update automatically.
- **Asynchronous Architecture:** All synchronization occurs in the background using threads.  
  This means you can continue downloading videos while the app syncs with the cloud without freezing or slowing down.
---
### Other Features
- About Dialog: Information about the software's version and credits.

# 🆘 TROUBLESHOOTING, FAQ, AND RESOURCES

---

## 🛠️ Troubleshooting

### 1. The download button does nothing  
**Cause:** The path to `yt-dlp` or `ffmpeg` is incorrect.

**Solution:**  
Go to **Edit > Preferences** and ensure that the paths point to the actual executable files.

---

# ❓ Frequently Asked Questions (FAQ)

**Q: Is my login information safe?**  
**A:** Yes. The application does not store your password locally. It only stores a session token (JWT) using the `RememberHelper`.

**Q: Can I use this for platforms other than YouTube?**  
**A:** Yes! While it is optimized for YouTube, the application uses **yt‑dlp** as its core engine, which supports [hundreds of websites](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md).


# 📚 Resources and Dependencies

The following open‑source tools were used for the development and operation of this project:

| Resource        | Purpose                           | Link                     |
|-----------------|-----------------------------------|---------------------------|
| **yt‑dlp**      | Multimedia download engine.        | [Official GitHub](https://github.com/yt-dlp/yt-dlp.git)         |
| **FFmpeg**      | Audio and video processing.        | [Official Website](https://www.ffmpeg.org/)          |

# 🎓 CREDITS

This project was developed by:

- **Jordi Gelabert**

### Powered by

<img width="150" height="100" alt="Java Logo" src="https://github.com/user-attachments/assets/b008272f-a755-49c1-b39d-1ad533a4d90c" />

and

<img width="300" height="70" alt="Azure Logo" src="https://github.com/user-attachments/assets/fd979b27-6870-40b8-94a3-a11cc747fc1a" />
