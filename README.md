<div align="center">

<img src="docs/banner.svg" width="100%" alt="Host-Yu — Your portable server. Original Host-Yu logo."/>

**Your phone. Your code. Your server.**

A local web and Python development workspace for Android.

`Android 8+` · `ARM64` · `Python 3.11` · `1.0.0`

[Features](#workspace) · [Screenshots](#on-device) · [Quick start](#quick-start) · [Release](#release)


**[Download v1.0.0 APK · 13.15 MB](https://github.com/krishn4w/Host-Yu/releases/download/v1.0.0/Host-Yu-1.0.0-arm64.apk)** (authorized repository users only)

SHA-256 (GitHub release asset metadata):

```text
da8791d078bb51f12d48b2ffc3bcdbb0126df3070b34fe2c722c23354dea2761
```

</div>

<img src="docs/overview.svg" width="100%" alt="Import, host, develop and inspect"/>

## Workspace

Host-Yu brings a local HTTP server, Python runtime, project manager and code editor to your phone. Import a website or a compatible Python project, press Host and open it in your browser. No desktop computer is required for this workflow.

| Runtime | Development |
| :--- | :--- |
| HTML / CSS / JavaScript | File and folder imports, ZIP projects |
| Python 3.11 / Flask / WSGI | Code workspace, up to 12 editor tabs |
| Localhost by default | Python console, server logs and response checks |
| Optional LAN access | File export, archive browsing and three themes |

## On device

<table>
<tr>
<td width="50%" align="center" valign="top"><strong>Home dashboard</strong><br/><a href="docs/screenshots/01-home.webp"><img src="docs/screenshots/01-home.webp" width="330" alt="Home dashboard"/></a><br/><sub>Import projects and manage running servers.</sub></td>
<td width="50%" align="center" valign="top"><strong>Project manager</strong><br/><a href="docs/screenshots/02-projects.webp"><img src="docs/screenshots/02-projects.webp" width="330" alt="Project manager"/></a><br/><sub>Start, stop, configure and inspect local projects.</sub></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><strong>Code workspace</strong><br/><a href="docs/screenshots/03-workspace.webp"><img src="docs/screenshots/03-workspace.webp" width="330" alt="Code workspace"/></a><br/><sub>Create, edit and save code directly on Android.</sub></td>
<td width="50%" align="center" valign="top"><strong>Python console</strong><br/><a href="docs/screenshots/04-console.webp"><img src="docs/screenshots/04-console.webp" width="330" alt="Python console"/></a><br/><sub>Run scripts and inspect server logs.</sub></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><strong>Developer tools</strong><br/><a href="docs/screenshots/05-tools.png"><img src="docs/screenshots/05-tools.png" width="330" alt="Developer tools"/></a><br/><sub>Access runtimes, project files and device network tools.</sub></td>
<td width="50%" align="center" valign="top"><strong>Personalization</strong><br/><a href="docs/screenshots/06-settings.webp"><img src="docs/screenshots/06-settings.webp" width="330" alt="Personalization"/></a><br/><sub>AMOLED Black, Dark Blue and White themes.</sub></td>
</tr>
</table>

<sub>Six genuine 674 × 1536 device screenshots. Click any image to open the original-size file. The private LAN address in Developer tools is masked.</sub>

## Features

### 01 / Local web hosting

- Import HTML, website folders and project ZIPs.
- Keep sibling assets when importing nested website entry pages.
- Start or stop a server, open it in your browser, copy its URL and check its response.
- Use localhost by default or enable LAN access for individual projects.

### 02 / Python workspace

- Host compatible Flask and WSGI applications using Python 3.11.
- Run trusted ordinary Python scripts in an interactive console.
- Inspect output and respond to `input()` prompts.
- View and copy server logs.

### 03 / Code and project management

- Create UTF-8 text files and folders, browse the project tree and open up to 12 editor tabs.
- Save edits, export individual files or export a complete workspace ZIP.
- Search projects, configure entry files and host saved website or Python files.
- Edit Java source as text; Java execution and compilation are not included.

### 04 / File tools

Browse ZIP, JAR and AAR archive contents without executing them. Open supported PDF, Office, image, audio, video and other file types in compatible installed applications. APK imports and previews are blocked.

### 05 / Personalization

AMOLED Black, Dark Blue and White themes. GitHub support, developer credit and offline privacy and terms pages. Local project configuration remains under the user's control.

## Quick start

1. Import a file, project folder or ZIP from Home. Import the entire website folder if CSS and JavaScript are separate.
2. Select **Host**, then **Open in browser**.
3. To edit code, open **Code workspace**, create or select a file, and save it. Choose **Host saved file** for a supported entry.
4. To run a regular Python script, select **Code workspace → More → Run current Python file**.

Localhost example: `http://127.0.0.1:8080`

## Engineering

| Specification | Detail |
| :--- | :--- |
| Application ID | `dev.hostyu` |
| Platform | Android 8.0+ (API 26), arm64 |
| Version | 1.0.0 · code 12 |
| Android SDK | Compile / target API 35 |
| Build tooling | JDK 17 · Gradle 8.9 · Build Tools 35.0.0 |
| Python runtime | Python 3.11 · Flask / WSGI |

The complete local source kit is awaiting repository upload. Build and signing instructions apply to that kit.

**12/12 supplied host-side test programs passed** under UTF-8. The first default-locale test run stopped at a Unicode path test; the UTF-8 rerun passed without source changes. Independent Android rebuild and signed-device acceptance remain pending.

[Verification report](docs/VERIFICATION.md) · [Build and signing checklist](docs/RELEASE.md) · [Changelog](CHANGELOG.md)

## Limits and privacy

Text editing supports UTF-8 files up to 512 KiB. ZIP import and workspace export are limited to 256 MiB and 10,000 entries. Imported files are edited as copies. Save important edits and inspect exports for hidden files such as `.env`.

LAN hosting uses plain HTTP without a login. Devices on the network may access served files; do not serve secrets or personal information. Only run Python code you trust, as it runs with the app's permissions. Host-Yu is not a public HTTPS tunnel or domain hosting service.

[Privacy Policy](PRIVACY.md) · [Terms and Conditions](TERMS.md)

## Release

**Host-Yu 1.0.0** — private release. The release notes report a signed arm64 APK. Repository access is required; independent signature and physical device acceptance checks remain separate.

[Releases](https://github.com/krishn4w/Host-Yu/releases)

---

<div align="center">
<img src="docs/original-logo.webp" width="92" alt="Original Host-Yu app logo"/>

**HOST-YU / Import. Host. Develop.**

An independent project by [KRISHN4W](https://github.com/krishn4w).

</div>


<sub>Part of the [KRISHN4W product collection](https://github.com/krishn4w#products). Documentation refreshed 7 December 2026.</sub>
