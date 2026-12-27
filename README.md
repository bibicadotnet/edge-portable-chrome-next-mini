# Microsoft Edge (Stable, Beta, Dev, Canary) Portable v2

No installation required. Keeps all history, cookies, extensions, and settings intact even when moved to another folder or device.

> **Security note:** Passwords and cookies are not tied to your Windows account. Anyone who copies the `Data` folder may be able to read them, so keep it private.

---

## Registry Isolation & Multi-Version Support

Microsoft Edge Multi Portable v2 configures the registry in a separate branch: `[HKEY_CURRENT_USER\SOFTWARE\Policies\Microsoft\Edge_Portable]`. It does not share policy branches with, or modify the settings of, the installed Edge.

This architecture allows you to run multiple Edge versions simultaneously (such as installed Edge alongside Portable builds, or different Portable releases like v110, v138, v148).

### Update / Migration Instructions:
1. Delete old `debloater.reg` / `debloat.reg` and `chrome++.ini` files if upgrading from older versions.
2. Run `update.bat` to update to the latest configuration files.
3. Run `debloat.reg` or `debloater-gui.bat` to apply registry settings to the new isolated branch.

> **Technical note:** With the default `policy_key=Portable`, all portable copies share `Policies\Microsoft\Edge_Portable`. To give a copy its own policies, set a different `policy_key` in its `chrome++.ini` and apply your registry settings to that branch.

---

## AppContainer Permissions

Edge's renderer AppContainer needs read access to the browser files. Without it, pages may stay blank. On startup, `version.dll` grants Read & Execute to `ALL APPLICATION PACKAGES` and `ALL RESTRICTED APPLICATION PACKAGES` where missing.

- If access is denied and UAC is set to "Never notify", it runs `icacls` with administrator rights.
- If permissions still cannot be granted, the renderer AppContainer is disabled for that session so pages still load (weaker isolation).

---

## Script Features

- **Automated Downloads:** Fetches the latest Edge x64 (Stable, Beta, Dev, or Canary) from [edge_installer_multi](https://github.com/bibicadotnet/edge_installer_multi/releases).
- **Extended Capabilities:** Integrates [chrome-next-mini](https://github.com/bibicadotnet/chrome-next-mini) for extra portability options and features.
- **Data Safety:** Manual update scripts keep your user data, settings, and profiles completely safe during updates.

**Quick Start:** Download the pre-built [release](https://github.com/bibicadotnet/edge-portable-chrome-next-mini/releases), extract, and run directly.

---

## Included Files & Purpose

| File | Purpose |
| --- | --- |
| `msedge.exe` | Main Microsoft Edge executable launcher. |
| `version.dll` | Hooking patch DLL required for portable operation and features bypass. |
| `chrome++.ini` | Main configuration file for `chrome-next-mini` portable features. |
| `bypass_windows_defender.bat` | Script to automatically add the current folder to Windows Defender exclusions. |
| `debloater-gui.bat` | Interactive GUI script to easily remove or restore optional Edge features and telemetry. |
| `default-apps-multi-profile.bat` | Utility to register and set Edge Portable as your default system browser. |
| `update.bat` | Updates the browser and launcher scripts to the latest release while preserving user data. |

---

## Known Issues & Limitations

### DRM Playback
Videos protected by DRM (such as Crunchyroll returning error `SHAK-6007`) will experience playback errors. This occurs because Secure Preferences checks are bypassed to achieve full portability.

### ⚠ Microsoft Defender Antivirus Warning

<details>
  <summary>Click to expand details</summary>

  Due to the hooking method (`version.dll`) used to run Microsoft Edge portably without installation, Microsoft Defender Antivirus or third-party security software may occasionally flag launcher files as false positives.

  If this occurs:
  1. Run `bypass_windows_defender.bat` to add the directory to your antivirus exclusions list.
  2. False positive detections usually resolve automatically after Defender definition updates.

  <img src="https://img.bibica.net/R09ou3pG.png" alt="Antivirus Detection Example">
</details>
