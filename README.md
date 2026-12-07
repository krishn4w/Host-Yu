<div align="center">
<img src="docs/banner.svg" width="100%" alt="Host-Yu — Your portable server"/>

<strong>Import. Host. Develop.</strong>

A local web and Python workbench for Android.

`Android 8+` · `ARM64` · `Python 3.11` · `1.0.0`

[Features](#workspace) · [Quick start](#quick-start) · [Privacy Policy](PRIVACY.md) · [Terms](TERMS.md) · [Release](#release)

</div>

## Workspace

| Instrument | What it does |
| :--- | :--- |
| Local server | Host HTML, CSS, JavaScript and compatible Flask/WSGI projects. |
| Project manager | Import files, folders or ZIPs; retain sibling website assets. |
| Code workspace | Create and edit UTF-8 files, organize folders and use up to 12 tabs. |
| Python console | Run trusted scripts, inspect output and reply to input() prompts. |
| Developer tools | Copy URLs, check responses, view logs and configure hosting. |
| File tools | Browse ZIP/JAR/AAR contents; open supported binary files in compatible apps. |

### 01 / Host your code

Import a supported project, choose its entry point and press **Host**. Open the local address in your browser. Localhost is the default; enable LAN access only for the project you intend to share on your network.

### 02 / Edit and organize

Use Explorer to create files and folders, open code, manage tabs and save changes. Export individual files or the workspace as a ZIP. Existing files imported through Android's picker are edited as copies.

### 03 / Python on Android

The Python 3.11 runtime supports compatible Flask/WSGI projects and ordinary trusted scripts. The interactive console supports output and replies to input prompts. Java files are editable, not runnable or compilable.

### 04 / Monitor and configure

Check the server response, view and copy logs, start or stop projects, and open the browser directly. Set the project's hosting configuration and enable LAN access when appropriate.

### 05 / Make it yours

Black AMOLED, Dark Blue and White themes, an adaptive server globe mark, GitHub support, and offline privacy and terms pages.

## On device

The launch package includes six genuine 674 × 1536 device captures: Home, Projects, Code workspace, Python console, Developer tools and Settings. The LAN address is masked in the Developer tools screenshot. Full-resolution image transfer to GitHub is pending; no compressed strips or broken image links are used.

## Quick start

1. **Home → Import project:** choose a website or Python entry, ZIP, or folder. Select the entire project for separate CSS and JavaScript assets.
2. Press **Host**, then **Open in browser**. For a workspace file, save it and use **Host saved file**.
3. For regular Python scripts, use **Code workspace → More → Run current Python file**.
4. In **Explorer**, create text files and folders; use **Save** for in-place saving or file/ZIP export.

## Limits and privacy

Only UTF-8 text up to 512 KiB is editable. APK imports and previews are blocked. ZIP import and workspace export are limited to 256 MiB and 10,000 entries. A compatible viewer is needed for other binary formats. Unsaved edits may be lost if Android stops the app. Exports may contain hidden source files such as .env; inspect them before sharing.

Local hosting uses plain HTTP without a login. LAN access makes served content reachable to other devices on the network; do not host secrets or personal data. Host-Yu does not provide public HTTPS tunnels or domain registration. Run only Python code you trust because it executes with the app's permissions.

[Privacy Policy](PRIVACY.md) · [Terms and Conditions](TERMS.md)

## Engineering

| Property | Value |
| :--- | :--- |
| Application ID | `dev.hostyu` |
| Android | 8.0+ / API 26 |
| Target / compile SDK | 35 |
| Version / code | 1.0.0 / 12 |
| Architecture | arm64-v8a |
| Runtime | Python 3.11 via Chaquopy; Flask 3.1.2 |
| Native source | Java 17 |

The local source kit uses Gradle 8.9, JDK 17, Android SDK 35 and Build Tools 35.0.0. Its complete source, examples and tests are awaiting repository transfer. The build instructions in [docs/RELEASE.md](docs/RELEASE.md) apply to that complete kit.

## Verification

**12 / 12 supplied host-side test programs passed** under a UTF-8 locale. An initial Unicode path test failed in the default locale; rerunning with UTF-8 passed without source changes. This is not an independent Android build or signed-device acceptance test.

[Verification report](docs/VERIFICATION.md)

## Release

**Host-Yu 1.0.0 · Private launch preparation**

The signed arm64 APK is not published. No unsigned or test APK download is offered. Complete source and original-resolution image uploads remain pending. [Changelog](CHANGELOG.md) · [Release checklist](docs/RELEASE.md)

---

<div align="center">
<strong>Host-Yu — Your portable server.</strong><br/>
An independent project by <a href="https://github.com/krishn4w">KRISHN4W</a>.
</div>
