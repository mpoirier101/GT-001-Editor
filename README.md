# GT-001 Editor

Unofficial Windows desktop editor for the BOSS GT-001 guitar effects processor.

GT-001 Editor focuses on the everyday patch workflow: select a patch, edit the temporary patch buffer over USB MIDI, and write the result back to a User patch slot when you are ready.

![GT-001 Editor screenshot](docs/assets/gt001-editor-screenshot.png)


## Status

The v1.0.1 UI-fix release is built on the hardware-validated v1.0.0 baseline. The editor sends MIDI SysEx write messages to your device, so use WRITE deliberately.

Working areas:

- USB MIDI connection and GT-001 identity/sync.
- User and Factory patch browser with patch names.
- Device-originated patch change detection when `SYSTEM: MIDI SETTING: PC OUT` is enabled.
- Effect chain display and positioning.
- Type-aware parameter panels for the main patch effects.
- Temporary patch editing.
- WRITE flow for saving the current temporary patch to a chosen User patch number and name.

Currently out of scope:

- SYSTEM, MIDI, USB, and other mostly set-once device settings.
- Patch librarian/import/export workflows.
- Editing quick settings and deep assignment/system pages.

## Requirements

- Windows 10 version 2004 or newer, or Windows 11.
- .NET 10 SDK for building from source.
- .NET 10 Windows Desktop Runtime for the installed application.
- BOSS GT-001 connected over USB.
- GT-001 MIDI receive channel set to channel 1.

The app uses the GT-001 USB MIDI ports:

- Main SysEx port: `GT-001 Ver1-1`
- Patch/program-change port, when present: `GT-001 Ver1-1 DAW CTRL`

## Safety Notes

The editor works against the GT-001 temporary patch buffer while you edit. Changes affect the current sound immediately, but they are not stored permanently until you use `WRITE`.

The `WRITE` button asks for a User patch destination and patch name. It overwrites that User patch on the device. Factory patches are treated as read-only.

Before using WRITE heavily, test with a patch slot you do not mind replacing.

## Build

Restore, build, and test with the normal .NET CLI:

```powershell
dotnet restore GT001.Editor.sln --configfile NuGet.Config
dotnet build GT001.Editor.sln --no-restore
dotnet test GT001.Editor.sln --no-build
```

Run the app from source:

```powershell
dotnet run --project src\GT001.Editor.App\GT001.Editor.App.csproj
```

Create a local publish folder:

```powershell
dotnet publish src\GT001.Editor.App\GT001.Editor.App.csproj -c Release -r win-x64 --self-contained false -o publish\GT001.Editor
```

## Basic Use

The editor stores its logs and future per-user settings under `%LocalAppData%\GT-001`.

1. Connect the GT-001 over USB.
2. Start GTe editor.
3. Select a patch from the User or Factory tabs.
4. Edit parameters in the main panel.
5. Click `WRITE` to save the current temporary patch to a User patch number and name.

## Repository Notes

The `reference/` and `screenshots/` folders are ignored intentionally. Do not commit Roland/BOSS manuals, copied manual tables, screenshots of vendor manuals, or other reference material unless you have the right to redistribute it.

The source code contains independently modeled parameter metadata needed by the editor, but this repository should not include the vendor PDFs themselves.

## Desktop Runtime

The editor uses WPF and the built-in Windows WinMM MIDI API. The installer is framework-dependent and does not bundle the .NET runtime.

## Disclaimer

This is an independent, unofficial project. It is not affiliated with, endorsed by, or supported by Roland Corporation or BOSS. Product names and trademarks belong to their respective owners.

## License

MIT. See [LICENSE](LICENSE).
