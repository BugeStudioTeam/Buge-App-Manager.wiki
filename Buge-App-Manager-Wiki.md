# Wiki for Buge App Manager

Welcome to the official Wiki for **Buge App Manager**!

Buge App Manager is a powerful Android utility application designed for advanced app and permission management. By integrating with **Shizuku** or **ROOT**, it allows you to gain granular control over your device's apps and permissions without requiring root access. Its interface follows the **Material Design 3 Expressive** guidelines, offering you a modern and intuitive experience.

This Wiki aims to help you fully understand and utilize Buge App Manager. Whether you are a first-time user or looking to explore advanced features, you will find the guides you need here.

---

## Getting Started

### 1. System Requirements
Before you begin, please ensure your device meets the following minimum requirements:
*   **Android Version**: Android 8.0 (API 26) or higher.
*   **Shizuku or ROOT**: The Shizuku or ROOT service must be installed and authorized on your device. Shizuku is the core bridge that enables this tool's advanced management features.

### 2. Installation
*   You can download the latest APK package from the [project's Releases page](https://github.com/BugeStudioTeam/Buge-App-Manager/releases) and install it.
*   The project also plans to be available on app stores like F-Droid. Please check the project homepage for the latest updates.

### 3. Authorizing Shizuku or ROOT
1.  Ensure the Shizuku or ROOT service is running on your device.
2.  Open Buge App Manager. The app will automatically detect the Shizuku or ROOT status.
3.  Follow the in-app prompts to authorize Buge App Manager to use the Shizuku or ROOT service. This step is necessary for all advanced features to work.

---

## Core Features Explained

The functionality of Buge App Manager is divided into several key modules:

### Apps Manager
You can comprehensively manage all applications on your device here, including both user-installed and system apps.
*   **Browse & Search**: View all installed apps in a list or grid layout, and use the quick search function.
*   **Basic Operations**: Perform actions such as **uninstall**, **enable/disable**, and **force stop** on any app.
*   **Restore System Apps**: If you have accidentally uninstalled certain system apps, you can attempt to **restore** them from here.
*   **View App Details**: Tap on any app to view detailed information, such as its package name, version, installation time, and storage usage.

### Permission Manager
This is one of the core features of Buge App Manager, offering more powerful and flexible permission management than the system's default settings.
*   **View by Category**: All sensitive permissions (e.g., Microphone, Camera, Location, Notifications, Phone, Contacts, Storage) are clearly grouped by category for a quick overview.
*   **Filter & Sort**: You can filter permissions by their **granted** or **denied** status, allowing you to quickly identify which apps hold specific permissions.
*   **Batch Operations**: This is a major highlight of the tool! You can select multiple apps at once to batch grant or revoke a specific permission. For example, you can disable the microphone permission for all apps with a single action, significantly improving management efficiency.
*   **Security Insights**: Through the clear visualization of granted permissions, you can quickly identify apps that might be overreaching, helping you optimize your device's security posture.

### Activities Launcher
This feature is intended for more advanced users and developers.
*   **Browse Activities**: View all activity components within an app (including unexported components that are not publicly available).
*   **Direct Launch**: You can directly launch a specific activity page of an app. This is often used for debugging or quickly accessing deep-link interfaces.

---

## Tutorial: How to Batch Manage App Permissions

**Use Case**: You have just installed a batch of new apps and want to quickly prevent all of them from accessing the "Location" permission.

1.  Open Buge App Manager and navigate to the **"Permission Manager"** tab.
2.  In the list of permission categories, tap on the **"Location"** category.
3.  The screen will display all apps that have requested location permission. You can see the current permission status (Allowed/Denied) for each app.
4.  Tap the **"Filter"** or **"Multi-select"** button (the exact UI may vary by version) and check all the apps you want to modify permissions for.
5.  Tap the **"Deny"** or **"Revoke"** button at the bottom and confirm the action.
6.  The location permission for all selected apps will be revoked in one go!

> **Video Tutorial**: Please refer to the video demo `VID_20260701_214307_767.2.mp4` provided in the project's README for a more visual walkthrough of this process.

---

## Supported Languages

Buge App Manager is dedicated to serving a global audience and currently supports the following languages:
*   English
*   简体中文 (zh)
*   日本語 (ja)
*   한국어 (ko)
*   Français (fr)
*   Deutsch (de)
*   Русский (ru)
*   Português (pt) / Português (Brasil) (pt-rBR)
*   Español (es)
*   العربية (ar)

If you would like to request support for a new language, please open an issue on the GitHub repository to let the developer know.

---

## Contributing & Feedback

Buge App Manager is an open-source project. We welcome any form of contribution!
*   **Report Bugs or Suggest Features**: Please submit them via the [Issues page](https://github.com/BugeStudioTeam/Buge-App-Manager/issues) on GitHub.
*   **Participate in Development**: You are welcome to fork the project and submit a Pull Request. The project is primarily developed using **Kotlin**.
*   **Stay Updated**: Give the project a **Star** on GitHub to receive notifications for future release updates.

---

## License

This project is open-sourced under the **GNU General Public License v3.0**. This means you are free to use, modify, and distribute the software, provided that any derivative work is also open-sourced under the same license.

---

We hope this Wiki helps you get the most out of Buge App Manager! If you have any further questions, please feel free to consult the project homepage or reach out to us.