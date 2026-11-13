# Settings Panel


<img width="650" alt="Settings Panel" src="https://github.com/user-attachments/assets/848c7399-0a73-41ed-9ebb-703796c973c5" />


The **Settings Panel** allows you to customize your profile, change the visual theme and interface language, inspect system diagnostics, and manage advanced application behavior.

---

## Main Settings Overview

### 1. Profile Avatar
Manage the visual representation of your local profile:
* **Change Avatar:** Opens a file chooser to upload a custom profile picture (displayed in the header and settings).
* **Delete Avatar:** Removes your current custom image and reverts to the default placeholder.

### 2. Account, Theme & Localization
Customize your credentials and application appearance:
* **Nickname:** Edit your display name. Click **Save Changes** to apply.
* **Change Password:** Opens a dialog to update your local profile password.
* **Theme Selector:** Switch between built-in color schemes (e.g., *Blush Pink*).
* **Language Selector:** Switch the UI language (English, Russian, Ukrainian).
  > **Note:** Changing the interface language requires restarting the application to reload all resource bundles properly.

### 3. System Diagnostics & Session
Real-time network, session, and uptime telemetry:
* **Network Info:** Displays your **Public IP**, **Local IP**, **MAC Address**, **Gateway IP**, and configured **DNS Servers**.
* **Session Timestamps:** Shows your account **Registered** date and **Last Login** timestamp.
* **Uptime:** Tracks both **App uptime** (current session duration) and **System uptime** (time since Windows boot).

**Logout** - Ends the current session and returns to the login screen.

**Advanced Settings** - Opens the detailed application preferences window.

---

# Advanced Settings

Clicking **Advanced Settings** opens a modal window with granular toggles for background behavior and integrations:

<img width="376" height="366" alt="image" src="https://github.com/user-attachments/assets/8161248e-ea8e-4bd0-b9b6-bb910c3dd118" />

---

| Preference Name | Description |
| :--- | :--- |
| **Enable Auto-update** | Automatically checks for new GitHub releases on startup (disabled in `dev` builds). |
| **Show Daily Quote** | Displays a motivational quote at the bottom of the Welcome screen. |
| **Birthday Reminders** | Enables notifications for upcoming saved birthdays. |
| **Use internet to download tools or get data** | Master switch for network features (required for Media Downloader, external tools like `yt-dlp`/`ffmpeg`, Public IP lookup, etc.). |
| **Send notification messages** | Allows the app to trigger desktop/in-app notifications. |
| **Save data after first login** | Remembers your session credentials so you don't have to log in manually every time. |
| **Minimize to tray on close** | Keeps JavaMultiTool running in the Windows system tray instead of exiting when clicking the `X` button. |
| **Launch at startup** | Automatically starts the application when you log into Windows. | |