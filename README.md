# StartupLens

Total Commander file system plugin to view, switch and clean up Windows startup entries, services, drivers and orphaned Explorer extensions.

Version 1.0.1 · 32 and 64 bit · English, German, Russian, Ukrainian, Danish, French · MIT License

## Requirements

- Total Commander 32 or 64 bit; tested with Total Commander 64 bit on Windows 11
- Windows 7 or newer

## Installation

Open `StartupLens-1.0.1.zip` in Total Commander and confirm the installation. StartupLens appears in the Network Neighborhood (`\\\`).

## Folders

| Folder | Content |
|---|---|
| Startup › Logon | Everything that starts at logon |
| Startup › Flagged | Entries that start and have an error or warning |
| Startup › Orphaned | Entries without a file, switches without an entry |
| Startup › Switched off | All disabled entries (also listed in Logon) |
| Startup › Deleted | Entries deleted with StartupLens, restorable |
| Services › All | All services |
| Services › Automatic | Services that start with Windows |
| Services › Disabled | Disabled services |
| Services › Flagged / Orphaned / Deleted | As in Startup; orphaned = program file missing |
| Drivers › All / Flagged / Orphaned / Deleted | Kernel and file system drivers |
| Explorer › Orphaned / Deleted | Explorer extensions whose program no longer exists |

Entries of Windows itself are hidden by default; a note file in each folder shows how many and toggles them with <kbd>Enter</kbd>.

Cleanup entries of Microsoft programs (e.g. OneDrive's `cmd /q /c del ...` RunOnce entries after an update) are named after the program, `OneDrive – Delete Cached ...`, so they sort next to it.

### Icons

| Icon | Meaning |
|---|---|
| Black prohibition sign on white | Switched off |
| Skull on white | Orphaned |
| Green / grey dot on the program icon | Service or driver running / stopped |
| Blue folder with play triangle | Startup |
| Grey folder with gear | Services |
| Violet folder with chip | Drivers |
| Teal folder with window | Explorer |

## Keys

| Key | Action |
|---|---|
| <kbd>Enter</kbd> / right click | Action menu |
| <kbd>Alt+Enter</kbd> | Windows properties of the shortcut or program |
| <kbd>F3</kbd> / <kbd>Ctrl+Q</kbd> | Plain-language report: what the entry does, where it is stored, hints, file, signature, history |
| <kbd>F5</kbd> into Startup › Logon | Create a new entry from an `.exe`, `.lnk` or script |
| <kbd>F8</kbd> | Delete with backup (policy entries cannot be deleted) |

### Action menu

Switch on / off · Edit · Add quotation marks · Delete · Restore / Delete backup (in Deleted) · Go to program folder · Open location · Search the web · Copy command line · VirusTotal: open page / get file status / get status of all · Show/hide Windows entries · Open backup folder · Open change log · New entry · Settings

Services additionally: Start · Stop · Restart · Start type (Automatic, Automatic (delayed), Manual, Disabled) · Open Services console

## Columns

Default view: Status, Hint, Signature, VirusTotal, Command.

The Hint column only shows what stands out, in words: errors and warnings such as `Missing file`, `Entry missing`, `Class missing`, `Unquoted path`, `Bad signature`, `User folder`, `No publisher`. Facts such as "All users" or "Run once" are listed in the F3 report under PROPERTIES.

Fields for custom column views: `Status`, `Hint`, `Command`, `Program`, `Location`, `Type`, `DisabledBy`, `DisabledSince`, `KeyChanged`, `Publisher`, `Version`, `FirstSeen`, `Created`, `Windows`, `Scope`, `Signature`, `VirusTotal`.

## Switching on and off

StartupLens uses the same switch as Task Manager (`...\Explorer\StartupApproved`); the entry itself stays unchanged. Entries of all users (HKLM) need one UAC prompt for all selected entries. Entries parked by Autoruns (`AutorunsDisabled`) or Startups (`Run-`) are recognised as switched off; "Switch on" brings them back.

A Task Manager that is already open shows the change only after it is restarted.

### Without registry (setting, on by default)

New entries become shortcuts in the Startup folder. Switching off moves a shortcut into a drawer next to the INI, switching on moves it back:

```
StartupLens_disabled\<computer>\<user>\     own entries
StartupLens_disabled\<computer>\AllUsers\   entries of all users
```

If the INI is on a USB drive, memory card or network drive, the drawer stays on the PC: `%LOCALAPPDATA%\StartupLens\Disabled` or `%ProgramData%\StartupLens\Disabled`. Run values are always switched with the Task Manager switch.

## New entries and delayed start

Copy a file into Startup › Logon or use "New entry…". Dialog: name, command line, for only me / all users, start immediately or after 30 sec., 1, 2, 3 or 5 min.

Delayed entries are tasks in Task Scheduler, folder `\StartupLens\`: logon trigger with delay, no administrator rights, no time limit, also on battery. They appear in Logon as "Task (delayed)" and can be switched, edited, deleted and restored. Switching between immediate and delayed moves the entry, with a backup of the old one.

## Delete, backup and restore

Before every delete or change StartupLens saves a backup in `StartupLens_backup\` next to the INI: registry entries as `.reg`, shortcuts as a copy, tasks as `.xml`. Each backup records the computer name.

Deleted entries appear in the Deleted folder of their area; "Restore" brings them back exactly as they were. <kbd>F8</kbd> there moves the backup to the recycle bin. A backup from another PC asks before restoring.

Every change made with StartupLens is a line in `StartupLens_changes.log` (time, action, name, location, backup, id); F3 shows the lines of an entry under HISTORY.

## Inventory

Windows does not record when a startup entry was created. `StartupLens_inv.ini` remembers when an entry was first seen, changed or removed ("gone since …"), plus signature and VirusTotal results per file version. Windows is still read fresh every time.

## Signature and VirusTotal

The signature is checked by Windows (`WinVerifyTrust`): embedded signature first, otherwise the Windows catalog. Nothing is downloaded.

With your own VirusTotal API key (Settings), "VirusTotal: get file status" shows how many scanners report a file, e.g. `0/74`. Only the SHA-256 is sent, never the file. The VirusTotal column shows stored results only; browsing never sends a query. "Get status of all" queries all files of the area in the background, one every 15 seconds (free key: 4 per minute, 500 per day).

## Services

Start, stop, restart and start type change directly in Total Commander. Actions that need administrator rights run through an elevated helper (`rundll32 StartupLens.wfx64,SvcHelper`) with one UAC prompt. Delete only for orphaned services, with a `.reg` backup of the whole service key; a restored service is active after a restart.

F3 shows service name, account, dependencies, dependent services and, for svchost services, the actual DLL.

## Drivers

View only: status, signature, VirusTotal. A wrongly switched driver can keep Windows from booting, so starting, stopping and start type changes are left to Device Manager. Only orphaned drivers (file missing) can be deleted, with a `.reg` backup.

## Explorer leftovers

Lists only orphaned Explorer extensions: context menu, drag and drop, property sheet, column and copy hook handlers, icon overlays, browser helper objects, shell service objects, shell execute hooks (HKLM 64/32 bit and HKCU). To see all extensions, use NirSoft ShellExView.

| Hint | Meaning |
|---|---|
| `Missing file` | The class is registered, its DLL is gone |
| `Class missing` | The entry points to a class that is not registered anymore |

F3 shows the CLSID and, if present, "Registered as" (the text the installer left under `Shell Extensions\Approved`). The web search uses the CLSID. Leftovers of Windows itself (e.g. WebCheck) count as Windows entries. Deleting removes only the reference, never the class; Explorer picks up the change after the next logon.

## Settings

Dialog: right-click StartupLens › Properties, or Settings in the action menu. File: `StartupLens.ini` in the plugin folder.

| Key | Values |
|---|---|
| `ShowWindows` | `1` = show entries of Windows itself |
| `Inventory` | `1` = keep the inventory (`StartupLens_inv.ini`) |
| `NoRegistry` | `1` = new entries as shortcuts, switch off by moving |
| `Search`, `SearchUrl` | `google`, `duckduckgo`, `bing`, `startpage`, `ecosia`, `custom` (`SearchUrl` with `%s`) |
| `Language` | Empty = like Total Commander; otherwise `eng`, `deu`, `rus`, `ukr`, `dan`, `fra` |
| `VirusTotalKey` | Your VirusTotal API key |

## Files

| File | Content |
|---|---|
| `StartupLens.ini` | Settings |
| `StartupLens_inv.ini` | Inventory |
| `StartupLens_changes.log` | Change log |
| `StartupLens_backup\` | Backups before deleting and changing |
| `StartupLens_disabled\` | Drawer for switched-off shortcuts |

## Languages

Folder `lang\`, one file per language, chosen by Total Commander's language file (`WCMD_DEU.LNG` → `deu.lng`). Missing texts come from English. The Russian, Ukrainian, Danish and French translations have not been reviewed by native speakers yet; corrections are welcome.

## Building

MinGW-w64 (C++17). `build.bat` builds release (`build.bat`), debug (`build.bat debug`) or a single bitness (`build.bat 32`, `build.bat 64`) into `out\`. Set the MinGW paths at the top of the file. No external libraries; Windows interfaces used: Registry, Service Control Manager, Task Scheduler (`schtasks`), Shell (`IShellLink`), `WinVerifyTrust`; `wintrust`, `crypt32`, `bcrypt`, `winhttp` and `comdlg32` are loaded on demand.

## Predecessors and thanks

StartupLens is a new development, inspired by the Total Commander plugins Startups and Services2 by Dalai. Thanks to Dalai for the groundwork and the kind consent to this implementation.

## License

MIT · Native2904
