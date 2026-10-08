# Installation

Download the appropriate build from the [WingSeek releases page](https://github.com/reeswag/WingSeek-App-Releases/releases).

## Windows

Download and extract the ZIP file from the release page.

If using the GPU build, ensure all part files are downloaded into the same folder, then use [7-Zip](https://www.7-zip.org/) to extract the `.part` files.

<img src="images/windows-extract-zip-context-menu.png" alt="Windows Extract All context-menu command for the WingSeek ZIP archive" width="400">

<img src="images/windows-7zip-multipart-archive-extraction.png" alt="7-Zip extraction options for the Windows multipart GPU archive" width="400">

Select WingSeek.exe and "Run as Administrator". If a warning appears, click **Yes**, or **More info**, then **Run anyway**.

<img src="images/windows-run-wingseek-as-administrator.png" alt="Windows context menu showing Run as administrator for WingSeek" width="400">

## macOS

Use the bundled [Sentinel app](https://github.com/alienator88/Sentinel) to bypass Gatekeeper restrictions on macOS. This is only required on first launch. Drag and drop all three apps — **WingSeek**, **WingSeek-Extract** and **WingSeek-Predict** — into **Allow unsigned app to launch**.

<img src="images/macos-sentinel-allow-unsigned-app.png" alt="Sentinel for macOS allowing an unsigned application to launch" width="400">

## Linux

Double-click the WingSeek executable, or navigate to the extracted directory in a terminal and run:

```bash
./WingSeek
```

---

**Previous:** [[← Home|Home]]

**Next:** [[Initial setup →|Getting-Started]]