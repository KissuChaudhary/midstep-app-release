# Midstep for Windows

Midstep brings everyday Windows tools to the top of your screen. Park a workspace with your next step, gather files with a shake, hide details in a screenshot or get back to a task that needs you.

**Windows 11 x64 · Free · No Midstep account required**

## Download

Get **Midstep-0.1.0-Setup.exe** from the [latest release](https://github.com/KissuChaudhary/midstep-app-release/releases/latest). The installer includes the required runtimes and installs for your Windows user only, without administrator rights.

This release is unsigned, so Windows may show an unknown publisher warning. Each release lists the installer's SHA-256. You can compare it with the file you downloaded:

```powershell
Get-FileHash .\Midstep-0.1.0-Setup.exe -Algorithm SHA256
```

After launch, hover over the notch or press **Ctrl + Alt + K** to find a tool. In the app, **Settings → About → Check for updates** looks for a newer build here.

## Your data

Midstep keeps its settings and history on your PC in `%LOCALAPPDATA%\Midstep`. Uninstalling removes the app and the startup entry and keeps that folder.

## More

Features, FAQ and updates: [midstep.app](https://midstep.app)

This repository holds releases only. The source code archives GitHub attaches to each release contain just this page.
