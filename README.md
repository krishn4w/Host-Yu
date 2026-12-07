<div align="center">
<img src="docs/banner.svg" width="100%" alt="Host-Yu — Your portable server"/>

# Host-Yu

**A local web and Python workbench for Android.**

Import a small project, host it on your phone, or edit its files without a PC.

*Created by krishn4w*

`Android 8+` · `ARM64` · `Python 3.11` · `1.0.0`

[Features](#what-it-does) · [Screenshots](#on-device) · [Privacy Policy](PRIVACY.md) · [Terms and Conditions](TERMS.md) · [Build and signing](docs/RELEASE.md) · [GitHub support](https://github.com/krishn4w)
</div>

## What it does

- Imports HTML, compatible Flask/WSGI Python, website folders, and project ZIPs. Website imports retain sibling assets even when the entry page is nested.
- Hosts on this phone by default. Enable LAN per project to let other devices on the same network connect. Running projects have local URL copying, a response check, and logs.
- Runs a trusted ordinary Python script in the Python console, with interactive input and output.
- Creates UTF-8 code/text files and folders. Explorer displays the project tree and up to 12 editor tabs. Save into the workspace or export one file or a ZIP.
- Browses ZIP/JAR/AAR archive contents without running anything. Common PDF, Office, image, audio, video and other archive formats open in a compatible app on the device.
- Offers Black AMOLED, Dark Blue, and White themes, plus GitHub support and offline privacy and terms pages in Settings.

## On device

Real device screenshots supplied by the developer, preserved at 674 × 1536 pixels. Tap any image to view the original-size capture. The LAN address in Developer tools is masked.

<table>
<tr>
<td align="center" width="50%"><strong>Home dashboard</strong><br/><a href="docs/screenshots/01-home.webp"><img src="docs/screenshots/01-home.webp" width="300" alt="Home dashboard"/></a></td>
<td align="center" width="50%"><strong>Project management</strong><br/><a href="docs/screenshots/02-projects.webp"><img src="docs/screenshots/02-projects.webp" width="300" alt="Project management"/></a></td>
</tr>
<tr>
<td align="center" width="50%"><strong>Code workspace</strong><br/><a href="docs/screenshots/03-workspace.webp"><img src="docs/screenshots/03-workspace.webp" width="300" alt="Code workspace"/></a></td>
<td align="center" width="50%"><strong>Python console and logs</strong><br/><a href="docs/screenshots/04-console.webp"><img src="docs/screenshots/04-console.webp" width="300" alt="Python console and logs"/></a></td>
</tr>
<tr>
<td align="center" width="50%"><strong>Developer tools</strong><br/><a href="docs/screenshots/05-tools.png"><img src="docs/screenshots/05-tools.png" width="300" alt="Developer tools"/></a></td>
<td align="center" width="50%"><strong>Settings and themes</strong><br/><a href="docs/screenshots/06-settings.webp"><img src="docs/screenshots/06-settings.webp" width="300" alt="Settings and themes"/></a></td>
</tr>
</table>

## On your phone

1. **Home → Import project** picks a website or Python entry, ZIP, or folder. Pick the whole project when CSS and JavaScript live in separate files.
2. Press **Host**, then **Open in browser**. For a workspace file, use **Host saved file** to choose the HTML or Flask/WSGI entry after saving.
3. For regular scripts, use **Code workspace → More → Run current Python file**.
4. For code, use **Code workspace → Explorer**. **New** makes a text file or folder; **Save** offers in-place save, single-file export, and workspace ZIP export.

## Limits and privacy

Only UTF-8 text up to 512 KiB is editable. Java sources can be edited but not compiled or run. APK imports and previews are blocked. A compatible viewer is required to open binary formats other than the supported archive listings. ZIP import and workspace export are limited to 256 MiB of data and 10,000 entries. Unsaved edits do not survive Android killing the app. Existing files imported through the picker are edited as copies. Exports can include hidden source files such as `.env`; check them before sharing.

Localhost is the default. LAN uses plain HTTP without a login: devices able to reach the host may be able to see its served files. Host-Yu doesn’t provide a public HTTPS tunnel or domain registration. Run only Python code you trust: it runs with Host-Yu’s app permissions.

## Build and sign

The complete source kit is still awaiting upload to this repository. Its build requires Android 8.0+ (API 26); this release APK is arm64. Build with JDK 17, Android SDK 35 and Build Tools 35.0.0, Python 3.11, and Gradle 8.9:

```sh
gradle assembleRelease
```

The output is `app/build/outputs/apk/release/app-release-unsigned.apk`. Sign a copy with your own release keystore before installing or distributing it. Keep the signing key backed up and out of GitHub. The release app ID is `dev.hostyu`; the recent Host-Yu Files preview uses a different ID. Keep them installed if you need their projects and export those projects first.

### Phone acceptance check

After signing, confirm the adaptive Home mark in all themes. Import a website with nested CSS/JS, start/stop localhost, and open the bundled example or a trusted Flask sample. In Explorer create and export a nested text file and try a PDF viewer. Verify the GitHub link, creator credit, and both policy screens. Check APK rejection using a file selected inside Host-Yu.

The GitHub mark is from Primer Octicons; its notice is bundled in the app and source.

## Verification and release status

All twelve supplied host-side test programs passed with a UTF-8 locale. An initial default-locale run stopped at a Unicode path test; rerunning with `LC_ALL=C.UTF-8` passed. This is not an independent Android build or a signed-APK acceptance test. No signed APK has been published. The unsigned APK checksum supplied in the complete launch kit is metadata, not independently verified. Public distribution awaits signing and the owner's approval.
