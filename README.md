# Dangerous Racing Coach

by Slanted Forehead Telemetry

A Windows app that runs quietly in the system tray, records your laps from iRacing or Ams2 in the background, and uploads them when you are online.

## Install (about 2 minutes)

1. Open the [latest release](https://github.com/extra-strength/slavic-racing-telemetry-releases/releases/latest) and download the file ending in `-Setup-x.y.z.exe`.
2. Double-click it. If Windows shows **Windows protected your PC**, click **More info**, then **Run anyway**. This appears because the installer is not code-signed yet.
3. The app starts in the system tray (bottom-right, near the clock; click the ^ arrow if you do not see it). 
4. Click the tray icon and choose **Open dashboard**. Enter your email, then the one-time code that is emailed to you. You stay signed in.
5. In **Settings**, paste your own OpenAI key if you want voice coaching.

## Everyday use

- Start iRacing (or Ams2). The tray menu shows which sim was detected. Drive laps; clean laps are recorded and uploaded automatically. Out-laps and in-laps are skipped.
- **Open overlays**, **Status** and **Check for updates** are in the tray menu. Closing the dashboard window keeps recording running.
- Updates download automatically and ask you to restart.

## Ams2 only

No extra program is needed: the app reads Ams2 directly. Turn on one setting inside the game, once: Options > System > Shared Memory = "Project CARS 2". The tray menu item AMS2 setup help repeats this, and the app reminds you if Ams2 is running but sharing nothing.

## If something goes wrong

Right-click the tray icon and choose **Copy error details**, then paste the text to whoever is supporting you.

## Uninstall

Windows Settings, Apps, Installed apps, Dangerous Racing Coach, Uninstall. For a completely clean reinstall, also delete the folder `%APPDATA%\Dangerous Racing Coach`.

---
Installers are published here by CI. No source code lives in this repo.

## Error reports

To help fix bugs quickly, the app sends a small error report (app version, Windows version, sim, the error text and the last few log lines) when something goes wrong and you are signed in. No lap or telemetry data is included. Turn it off any time: right-click the tray icon and untick "Send error reports (helps fix bugs)".
