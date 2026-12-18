# Updates and diagnostics

Find the installed version at the bottom of the main window. WingSeek checks GitHub at startup when a check is due, normally once per day. Use **Preferences → Check for updates** to check immediately.

<img src="images/diagnostics.png" alt="Update check, packaged helper tests, full diagnostics, online connection test and log controls" width="940">

## Windows patches

Windows patches let you install **minor app updates without downloading the entire app again**. Your recordings, analysis results and settings stay in place.

If you’re using a beta, [[install the full Windows release|Installation#windows]] first. From V1.0 onwards, WingSeek offers a patch when one is available for your version and edition.

1. Save your work and let any running jobs finish.
2. Open **Preferences → Check for updates** and click **Download patch**.
3. Once WingSeek verifies the download, click **Close and install**.
4. Check that the installer shows your WingSeek folder. If asked to select it, choose the folder containing `WingSeek.exe` and `version.json`.
5. Click **Apply patch**. When the installer confirms the update is complete, reopen WingSeek.

If an update is available but you don’t see **Download patch**, follow the full release instructions below.

## Full releases

**Major updates require you to download the entire app again** because they include new or updated files that a patch cannot install.

Patches are currently available only on **Windows**. On **macOS and Linux**, download the full app for every update, including minor ones.

1. Save your work and close WingSeek.
2. Visit [WingSeek releases](https://github.com/reeswag/WingSeek-App-Releases/releases) and download the latest full release for your operating system and edition.
3. Follow the [[installation instructions|Installation]]. Keep your existing folder until you’ve checked that the new version opens and you can access your recordings, analysis results and saved settings.

## Diagnose a problem

| Preferences action | What to check |
| --- | --- |
| Check Packaged Helpers | Start here if motion extraction or prediction fails to launch. |
| Run full app diagnostic tests | Run the broader offline tests in a packaged installation. Follow progress in Preferences. |
| Test GitHub connection (online) | Test the update connection separately. Check the message for certificate, network or GitHub API errors. |
| Open Log Folder | Locate diagnostic results after a test. |
| Export Log | Save a copy for investigation. Check paths and survey information before sharing. |

For an error affecting one recording, inspect the analysis logs first. See [[Troubleshooting]].

---

**Previous** [[Model fine-tuning|Model-Fine-Tuning]] · **Next** [[Troubleshooting|Troubleshooting]]
