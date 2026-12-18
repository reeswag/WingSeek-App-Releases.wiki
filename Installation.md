# Installation

Download the full V1.0 release for your operating system from [WingSeek releases](https://github.com/reeswag/WingSeek-App-Releases/releases). Upgrading from a beta requires the full release. Keep your existing recordings, analysis folders and saved configurations until you have verified the new installation.

Extract the complete folder to a writable location. Keep `version.json`, `configs` and the supplied helper applications together. WingSeek uses these files to identify the installed version, detect motion and run predictions.

## Windows

1. Choose the CPU edition for general use or the CUDA edition for a compatible NVIDIA system.
2. Extract the ZIP using Extract All. For a multipart download, put every part in the same folder and use [7-Zip](https://www.7-zip.org/) to extract from the first part.
3. Open `WingSeek.exe` from the extracted folder. Leave the `internals` folder in place. If Windows blocks the file, check its source and follow your organisation’s software approval process.

<img src="images/windows-extract-zip-context-menu.png" alt="Windows Extract All command" width="360">

Once you’ve installed V1.0, you can use [[Windows patches|Updates-and-Diagnostics#windows-patches]] for minor updates without downloading the entire app again.

## macOS

Download the Apple Silicon release from [WingSeek releases](https://github.com/reeswag/WingSeek-App-Releases/releases). Move the complete WingSeek folder to a permanent location and keep all three WingSeek apps together.

### First launch with Sentinel

[Sentinel](https://github.com/alienator88/Sentinel) is bundled with the macOS release. Before opening WingSeek for the first time, drag all three WingSeek apps into Sentinel.

1. Open the bundled Sentinel app and leave Gatekeeper enabled.
2. Drag each of the following apps into the left-hand box labelled “Allow unsigned app to launch”.
    - `WingSeek.app`
    - `WingSeek-Extract.app`
    - `WingSeek-Predict.app`
3. Once you’ve added all three apps, open `WingSeek.app`.
4. Go to Preferences → Check Packaged Helpers to confirm that both helpers can start.

<img src="images/macos-sentinel-allow-unsigned-app.png" alt="Sentinel with the Allow unsigned app to launch box on the left and Gatekeeper enabled" width="440">

Only approve apps from a release you trust. If macOS reports malware or a damaged app, stop and check [Apple’s guidance](https://support.apple.com/en-us/102445).

## Linux

Choose the CPU or compatible NVIDIA GPU build. Open a terminal in the extracted folder and run

```bash
./WingSeek
```

## Check the installation

Open Preferences → Check Packaged Helpers to test whether the installed applications can start. See [[Updates and diagnostics|Updates-and-Diagnostics]] if a check fails.

---

**Previous** [[Home|Home]] · **Next** [[Initial setup|Getting-Started]]
