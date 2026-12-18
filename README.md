# StartupLens

<img width="1859" height="973" alt="2026-12-18_111029" src="https://github.com/user-attachments/assets/35fddcda-cdfa-46aa-81a2-61b19253a36d" />


Total Commander file system plugin to view, switch and clean up Windows startup entries, services, drivers, Explorer extensions, system locations (codecs, network, security, printing) and scheduled tasks.

Version 1.8.0 · 32 and 64 bit · English, German, Russian, Ukrainian, Danish, French · MIT License

## Requirements

- Total Commander 32 or 64 bit; tested with Total Commander 64 bit on Windows 11
- Windows 7 or newer

## Installation

Open `StartupLens-1.8.0.zip` in Total Commander and confirm the installation. StartupLens appears in the Network Neighborhood (`\\\`).

## New in 1.8

- **One service window (Alt+Enter):** tab Overview (all values and the action buttons) plus the edit tabs General, Log on, Recovery, Dependencies, Privileges, with OK / Cancel / Apply. <kbd>F4</kbd>, "Edit…" and <kbd>Alt+Shift+Enter</kbd> open it on General; <kbd>Ctrl+T</kbd> jumps to the start type. Services with start protection: edit tabs greyed out.
- **Own windows in Total Commander's colours:** Settings, Filter, Edit and the service window take the colours of the file list, light and dark. Buttons, check boxes, option buttons, lists and tabs are drawn by StartupLens itself (`DialogColors=0` switches this off).
- **Tooltips like Total Commander's:** colours of Configuration › Colours › Tooltip (`HintBackground`, `HintForeground`, `HintBorder`); without them the yellow Windows info colour, like Total Commander.
- **Short messages as a tooltip** under the current line instead of a window (setting Messages, `InfoTooltip`). Questions and errors stay windows.
- **Dependencies:** <kbd>Ctrl+Shift+Enter</kbd> can select all targets in the list like the Space key (setting `DependencyMode`); with <kbd>Alt</kbd> the services that need this one.
- **Registry jump to the value:** "Open location" in the Registry plugin puts the cursor on the value itself (also with `[colon]`, `[bslash]`, `[dot]` names, read from `registry_vk.ini`). A 32-bit Total Commander opens the 64-bit Registry Editor.
- **Folders Enabled / Disabled** in Startup, Drivers, Explorer, System and Tasks; the state reads "Enabled".
- **Icons:** smaller corner from 24 px with a soft edge; a running service with start type Disabled shows the green corner plus a frame in contrast to the list background.
- **Templates of per-user services** (e.g. `WpnUserService`): <kbd>Ctrl+Enter</kbd> and the menu offer the start type (takes effect at the next logon).
- **Keys that do nothing say why** (e.g. in Deleted) instead of going silently to Total Commander's command line.
- **Report:** rundll32 and Active Setup entries show the called function and whether it exists in the file (read from the export table, without loading the DLL); Active Setup entries with only an argument (e.g. Themes Setup `/UserInstall`) show the DLL from `ShellComponent`. DLL paths without quotation marks (e.g. HashTab) are recognised.

## Folders

| Folder | Content |
|---|---|
| Startup › All | Everything that starts at logon (until 1.3: Logon) |
| Startup › Flagged | Entries that start and have an error or warning |
| Startup › Orphaned | Entries without a file, switches without an entry |
| Startup › Enabled / Disabled | All switched-on / switched-off entries (also listed in All; the old name Switched off still works as a path) |
| Startup › Deleted | Entries deleted with StartupLens, restorable |
| Services › All | All services |
| Services › Automatic | Services that start with Windows |
| Services › Disabled | Disabled services |
| Services › Running / Stopped | By state, handy in TC's folder tree |
| Services › Stopped with error | Ended with an error code, or Automatic and never started (red) |
| Services › Flagged / Orphaned / Deleted | As in Startup; orphaned = program file missing |
| Drivers › All / Enabled / Disabled / Flagged / Orphaned / Deleted | Kernel and file system drivers |
| Explorer › All / Enabled / Disabled / Flagged | All Explorer extensions (context menu, overlays, hooks ...); switch via Shell Extensions\Blocked |
| Explorer › Orphaned / Deleted | Explorer extensions whose program no longer exists |
| System › All | Everything Windows loads deep in the system, plus Known DLLs (view only) |
| System › Codecs | Drivers32, DirectShow filters, Media Foundation transforms |
| System › Network | Winsock providers and namespaces (view only), network providers |
| System › Security | LSA packages, SecurityProviders, Winlogon Notify/GPExtensions, AppInit_DLLs, IFEO debugger, SilentProcessExit, Command Processor AutoRun, BootExecute |
| System › Printing | Print monitors and providers |
| System › Enabled / Disabled / Flagged / Orphaned / Deleted | As in the other areas |
| Tasks › All | All tasks of the Task Scheduler |
| Tasks › At logon or startup / Scheduled / Enabled / Disabled | By trigger and state |
| Tasks › Flagged / Orphaned / Deleted | As in the other areas |

Entries of Windows itself are shown or hidden with the filter (<kbd>Ctrl+Enter</kbd> on `[..]`), together with Microsoft programs, other programs, state and start type; at start everything is shown. The note line `[N Windows entries hidden].txt` and the setting "Show entries of Windows itself in" are gone since 1.7. Windows entries in Explorer, System and Tasks ask twice before switching or deleting. System entries are switched off like in Autoruns: moved into a `StartupLensDisabled` subkey at the same place. Task folders (Flagged, Orphaned, Stopped with error) turn grey when there is nothing to do in them. Empty folders are really empty; the Deleted folder only appears when the area has backups.

Cleanup entries of Microsoft programs (e.g. OneDrive's `cmd /q /c del ...` RunOnce entries after an update) are named after the program, `OneDrive – Delete Cached ...`, so they sort next to it.

### Icons

| Icon | Meaning |
|---|---|
| Corner, bottom right | green = running, red = not running (services, drivers, startup programs, running tasks) |
| Frame (services, drivers) | blue = Manual, red = should run but does not ("red + red"), none = Automatic |
| Gear | Service or driver (instead of the program icon, which would mostly be svchost) |
| Red prohibition sign, bottom right | Switched off / disabled |
| Red question mark on white | Orphaned |
| Blue folder with play triangle | Startup |
| Grey folder with gear | Services |
| Violet folder with chip | Drivers |
| Teal folder with window | Explorer |
| Orange folder with shield | System |
| Green folder with clock | Tasks |

## Keys

| Key | Action |
|---|---|
| <kbd>Enter</kbd> / double click | Action menu, or switch on/off directly (Settings › Operation; services: start/stop or a quick menu) |
| <kbd>Alt+Enter</kbd> | Properties window (see below) |
| <kbd>Alt+Enter</kbd> / <kbd>Ctrl</kbd>+right-click on `[..]` | Settings (1.7, any folder of the plugin) |
| <kbd>Ctrl+Enter</kbd> / <kbd>Ctrl</kbd>+click on `[..]` | Filter window: origin, state, start type, with counts (1.7) |
| <kbd>Alt+Enter</kbd> on StartupLens in `\\\` | Settings |
| <kbd>F3</kbd> / <kbd>Ctrl+Q</kbd> | Plain-language report: what the entry does, where it is stored, hints, file, signature, history |
| <kbd>F5</kbd> into Startup › All | Create a new entry from an `.exe`, `.lnk` or script |
| <kbd>F8</kbd> / <kbd>Del</kbd> | Delete with backup (policy entries cannot be deleted); with "Keys on entries" one question of StartupLens that names what is deleted |
| <kbd>Ctrl+Enter</kbd> on an entry | Service: start type menu; other areas: switch on/off at once (setting "Keys on entries", off by default) |
| <kbd>Shift+Enter</kbd> on an entry | Open location: registry key, Startup folder, task in TaskPlan or Task Scheduler (same setting) |
| <kbd>Ctrl+Shift+Enter</kbd> on a service or driver | Jump to a dependency: one = cursor goes straight to it, several = menu "Depends on" / "Needed by"; if the target is not in the current folder, StartupLens switches to All first (same setting, 1.7) |

Total Commander passes only Enter and Alt+Enter to a file system plugin, and nothing at all on `[..]`. Since 1.7 StartupLens watches the keys of the two file lists with a Windows hook for the Total Commander thread only (like the "Plugins" plugin) and acts only on `[..]` inside StartupLens; every other key goes to Total Commander unchanged. Hovering the mouse over `[..]` shows the keys and clicks as a tooltip titled "StartupLens" (setting `ShowTooltip`, default on). Keys on entries are off by default (setting `EntryKeys`): on an entry, Ctrl+Enter opens the start type menu of a service (other areas: on/off) and Shift+Enter opens its location (registry key, Startup folder, Task Scheduler). Del/F8 on entries asks one question of its own that says what is really deleted (kind, name, location; a list for several), instead of Total Commander's "delete file?". Inside its own properties window StartupLens owns every key.

### Properties window (Alt+Enter)

All values can be selected and copied (double click selects all): name, location, command line, program (or "started via" + target), arguments – for services also display name, description, account, depends on, needed by, and a start type choice.

| Key | Action |
|---|---|
| <kbd>Space</kbd> | Switch on/off, or start/stop a service |
| <kbd>F4</kbd> | Edit (startup entries; services: window like the Services console, 1.7) |
| <kbd>F8</kbd> / <kbd>Del</kbd> | Delete |
| <kbd>Ctrl+G</kbd> | Open location (registry key, Startup folder or Task Scheduler) |
| <kbd>F3</kbd> | Report |
| <kbd>Ctrl+R</kbd> | Restart service |
| <kbd>Ctrl+T</kbd> | Choose start type |
| <kbd>Ctrl+D</kbd> | Jump to a dependent service (1.7) |
| <kbd>Alt+Enter</kbd> | Windows file properties |
| <kbd>Shift+F10</kbd> | Full menu |
| <kbd>Esc</kbd> | Close |

### Action menu

| Group | Items |
|---|---|
| Act | Switch on/off · Start · Stop · Restart · Start type › · Log on as › · Edit · Add quotation marks · Delete (Del) · Copy › (command line, program, location, name, service name, CLSID) · Restore / Delete backup (in Deleted) |
| Learn | Properties (Alt+Enter) · Report (F3) · Open program folder · Open registry key / Startup folder / Task Scheduler · Services console · Search the web (file name) |
| General | New entry (Startup) · New service (Services) · Open change log |
| VirusTotal › | Open page · Get file status · Get status of all |

The first item is preselected (Enter Enter). Keys that work directly in the list are shown right-aligned, as in browser menus.

## Columns

Default view: Status, Start type, Hint, Signature, VirusTotal, Command, Location, with a horizontal scrollbar. Other columns: a Total Commander custom column view (all fields under "Plugin › StartupLens") or `Columns=` in StartupLens.ini (takes effect after restarting Total Commander; the plugin interface has one default view for all folders). For different columns per area use a Total Commander custom column view with "Automatically switch to this view" for `\\\StartupLens\*`. Note: such a custom view always wins – while it exists, Total Commander does not ask the plugin for its default view.

Icons (1.7): a large corner bottom right, green = running, red = not running – two states only. Services and drivers show a gear plus a frame as second piece of news: blue = Manual, red = should run but does not (Automatic and never started, or ended with an error code), no frame = Automatic. Startup programs (.exe from Run, policies, Startup folder) get the corner when StartupLens can check the process; RunOnce, Active Setup, Explorer and System have no corner. Switched-off entries show a red prohibition sign, orphaned ones a red question mark. The column State keeps the finer split (Problem, Running, Standby, Idle, Done, Disabled). Settings › Display › Icons "Traffic lights" shows only a lamp instead (green, red, grey = no state).

Optional columns: PID (process number of running services and startup programs), Service name, State (`1 Problem` … `6 Disabled`; sorting by it groups the colours), Risk (`1 High`, `2 Medium`, `3 Low`, `4 Windows`: how suspicious the program looks, judged cautiously from signature, place, script hosts and VirusTotal; words instead of a percentage that would pretend precision), Trigger, Next run, Last run (tasks). Service state is read fresh each time a folder is entered; Ctrl+R reloads at once.

The Hint column only shows what stands out, in words: errors and warnings such as `Missing file`, `Entry missing`, `Class missing`, `Unquoted path`, `Bad signature`, `User folder`, `No publisher`. Facts such as "All users" or "Run once" are listed in the F3 report under PROPERTIES.

Fields for custom column views: `Status`, `Hint`, `Command`, `Program`, `Location`, `Type`, `DisabledBy`, `DisabledSince`, `KeyChanged`, `Publisher`, `Version`, `FirstSeen`, `Created`, `Origin` (Windows / Program; until 1.3 `Windows`), `Scope`, `Signature`, `VirusTotal`, `StartType`, `ServiceName`, `State`, `Trigger`, `NextRun`, `LastRun`, `LastResult`, `Risk`, `PID`.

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

Copy a file into Startup › All or use "New entry…". Dialog: name, command line, for only me / all users, start immediately or after 30 sec., 1, 2, 3 or 5 min.

Delayed entries are tasks in Task Scheduler, folder `\StartupLens\`: logon trigger with delay, no administrator rights, no time limit, also on battery. They appear in Startup › All as "Task (delayed)" and can be switched, edited, deleted and restored. Switching between immediate and delayed moves the entry, with a backup of the old one.

## Delete, backup and restore

Before every delete or change StartupLens saves a backup in `StartupLens_backup\` next to the INI: registry entries as `.reg`, shortcuts as a copy, tasks as `.xml`. Each backup records the computer name.

Deleted entries appear in the Deleted folder of their area; "Restore" brings them back exactly as they were. <kbd>F8</kbd> there moves the backup to the recycle bin. A backup from another PC asks before restoring.

Every change made with StartupLens is a line in `StartupLens_changes.log` (time, action, name, location, backup, id); F3 shows the lines of an entry under HISTORY.

## Inventory

Windows does not record when a startup entry was created. `StartupLens_inv_<computer>.ini` remembers when an entry was first seen, changed or removed ("gone since …"), plus signature and VirusTotal results per file version. Windows is still read fresh every time.

## Signature and VirusTotal

The signature is checked by Windows (`WinVerifyTrust`): embedded signature first, otherwise the Windows catalog. Nothing is downloaded.

With your own VirusTotal API key (Settings), "VirusTotal: get file status" shows how many scanners report a file, e.g. `0/74`. Only the SHA-256 is sent, never the file. The VirusTotal column shows stored results only; browsing never sends a query. "Get status of all" queries all files of the area in the background, one every 15 seconds (free key: 4 per minute, 500 per day).

## Services

Start, stop, restart and start type change directly in Total Commander.

**Edit and create (1.7).** <kbd>F4</kbd> in Alt+Enter or "Edit…" in the service menu opens a window with tabs, like the Services console:

| Tab | Settings |
|---|---|
| General | Service name (only for a new service), display name, description, program path with arguments, start type |
| Log on | Local System, Local Service, Network Service or this account with password; StartupLens gives the account the right "Log on as a service", like the Services console |
| Recovery | First, second and later failures: take no action, restart the service, run a program, restart the computer; reset fail count after N days, wait before the action, also act when the service stops with an error |
| Dependencies | Depends on (one service per line, groups with `+`), needed by (read only) |
| Privileges | Required privileges (one per line); this can only restrict a service, never give it more rights |

Only what changed is written (`ChangeServiceConfig`, `ChangeServiceConfig2`), after a `.reg` backup of the whole service key. Windows services ask first and list what changes. "New service…" in the Services menu creates a service in its own process (`CreateService`). If the program is not found, StartupLens warns – the usual mistake is quotation marks around the whole command instead of only around the program. Passwords for the elevated helper are encrypted with Windows DPAPI (only your own account can read them) and the helper file is deleted right away. Tasks are not edited in StartupLens: "Edit" opens TaskPlan if it is installed in Total Commander (cursor on the task), otherwise the Windows Task Scheduler with the task path on the clipboard (it cannot select a task by itself).

 Actions that need administrator rights run through an elevated helper (`rundll32 StartupLens.wfx64,SvcHelper`) with one UAC prompt. "Log on as" switches between Local System, Local Service and Network Service (no password needed; only services in their own process; any other account: Edit › Log on). Services with Windows start protection (e.g. WinDefend, WaaSMedicSvc) show a line "Start protection" in Alt+Enter/F3; their start type and account cannot be changed even as administrator, so StartupLens shows the start type greyed out and says why (1.7). For services in a shared svchost process the account line says that all services of the group use it. <kbd>Del</kbd>/<kbd>F8</kbd> deletes a service, stopping it first, with a `.reg` backup of the whole service key. Windows services ask a second time for both. A restored service is active after a restart.

F3 and Alt+Enter show service name, account and its kind (virtual account `NT SERVICE\…`, managed service account `…$`), own or shared process with svchost group, 32 or 64 bit, dependencies, dependent services and, for svchost services, the actual DLL.

## Drivers

View only: status, signature, VirusTotal. A wrongly switched driver can keep Windows from booting, so starting, stopping and start type changes are left to Device Manager. Only orphaned drivers (file missing) can be deleted, with a `.reg` backup.

## Other logon locations

Besides the places Task Manager uses, StartupLens reads the other logon locations of Autoruns' Logon tab. They appear in Startup › All; the column Type names the location.

| Location | Key |
|---|---|
| Active Setup | `HKLM\SOFTWARE\Microsoft\Active Setup\Installed Components\*` (64 and 32 bit) `StubPath` |
| Winlogon | `HKLM\...\Windows NT\CurrentVersion\Winlogon` `Userinit`, `Shell`, `Taskman`, `AppSetup`, `VmApplet` (HKCU: `Shell`, `Taskman`) |
| Windows | `...\Windows NT\CurrentVersion\Windows` `Load`, `Run`, `IconServiceLib` |
| RunServices, RunServicesOnce, RunOnceEx | `...\CurrentVersion\` (HKLM 64/32 bit, HKCU) |
| Terminal Server | `...\Terminal Server\Install\...\Run`, `RunOnce`, `RunOnceEx`; RDP `StartupPrograms`, `InitialProgram` |
| Policy Shell | `...\CurrentVersion\Policies\System` `Shell` |
| Logon script | `HKCU\Environment` `UserInitMprLogonScript` |
| SafeBoot | `HKLM\SYSTEM\CurrentControlSet\Control\SafeBoot` `AlternateShell` |

These entries cannot be switched off (there is no Task Manager switch) but can be deleted with a backup. Values Windows needs to start (Winlogon `Shell`/`Userinit`, `AlternateShell`, `IconServiceLib`, RDP `StartupPrograms`) are never deleted. Active Setup entries with `IsInstalled=0` are listed as "Off" (Windows skips them); without a name, the file description is used, then `ComponentID`.

## Explorer extensions

Since 1.4 Explorer › All lists all Explorer extensions: context menu, drag and drop, property sheet, column and copy hook handlers, icon overlays, browser helper objects, shell service objects, shell execute hooks (HKLM 64/32 bit and HKCU). Switching off uses `Shell Extensions\Blocked`; Explorer picks up the change after it restarts. Explorer › Orphaned lists the leftovers:

| Hint | Meaning |
|---|---|
| `Missing file` | The class is registered, its DLL is gone |
| `Class missing` | The entry points to a class that is not registered anymore |

F3 shows the CLSID and, if present, "Registered as" (the text the installer left under `Shell Extensions\Approved`). The web search uses the CLSID. Leftovers of Windows itself (e.g. WebCheck) count as Windows entries. Deleting removes only the reference, never the class; Explorer picks up the change after the next logon.

## Settings

Dialog: <kbd>Alt+Enter</kbd> on `[..]` in any folder of StartupLens, on StartupLens in `\\\`, or the line "Settings" in the main folder (labels are short, hover for the explanation). Settings are deliberately not in the action menu. The dialogs use the colours of the Total Commander file list (`BackColor`/`ForeColor`, light and dark, 1.8) and follow its dark mode (`DarkMode` in wincmd.ini: off / like apps / on). File: `StartupLens.ini` in the plugin folder.

| Key | Values |
|---|---|
| `ShowSettingsEntry` | `1` = line "Settings" in the main folder (default) |
| `ShowTooltip` | `1` = tooltip over `[..]` with the keys (default) |
| `EntryKeys` | `1` = keys on entries: Ctrl+Enter, Shift+Enter, Del/F8 with own question; `0` = these keys do what Total Commander does (default) |
| `InfoTooltip` | `0` = short information as a window (default), `3`/`5`/`10` = as a tooltip under the line for N seconds |
| `DependencyMode` | `menu` = Ctrl+Shift+Enter with several dependencies shows a menu (default), `select` = selects them in the list like the Space key |
| `DialogColors` | `1` = own windows in Total Commander's list colours (default), `0` = Windows colours as before 1.8 |
| `Inventory` | `1` = keep the inventory (`StartupLens_inv_<computer>.ini`) |
| `Columns` | Columns of the default view, e.g. `Status,StartType,Hint,Signature,VirusTotal,Command,Location` |
| `Enter` | `menu` = Enter opens the action menu, `toggle` = Enter switches on/off (services: start/stop), `quick` = switches on/off, services get a quick menu (start/stop/restart, start type, More…) |
| `Icons` | `program` = program icons (services/drivers: gear) with corner and frame, `lamp` = traffic lights |
| `OpenIn` | Where jumps open (program folder, location, plugin): `newtab`, `othernewtab`, `other`, `same` |
| `JumpWidthRegistry`, `JumpWidthFolder`, `JumpWidthTaskPlan` | Width of the target side after a jump: `keep`, `50`, `100` (defaults 50, 50, 100; TC commands cm_50Percent / cm_100Percent) |
| `RegistryPlugin` | `1` = "Open location" opens registry keys in the Total Commander plugin `RegistryPluginPath` (default `\\\Registry\`), `0` = Registry Editor |
| `NoRegistry` | `1` = new entries as shortcuts, switch off by moving |
| `Search`, `SearchUrl` | `google`, `duckduckgo`, `bing`, `startpage`, `ecosia`, `custom` (`SearchUrl` with `%s`) |
| `Language` | Empty = like Total Commander; otherwise `eng`, `deu`, `rus`, `ukr`, `dan`, `fra` |
| `VirusTotalKey` | Your VirusTotal API key |

## Files

| File | Content |
|---|---|
| `StartupLens.ini` | Settings |
| `StartupLens_inv_<computer>.ini` | Inventory, one per computer (one Total Commander copy on several PCs mixes nothing; an old `StartupLens_inv.ini` is taken over by the first PC that opens it) |
| `StartupLens_changes.log` | Change log, with the computer on every line |
| `StartupLens_backup\` | Backups before deleting and changing |
| `StartupLens_disabled\` | Drawer for switched-off shortcuts |

## Languages

Folder `lang\`, one file per language, chosen by Total Commander's language file (`WCMD_DEU.LNG` → `deu.lng`). Missing texts come from English. The Russian, Ukrainian, Danish and French translations have not been reviewed by native speakers yet; corrections are welcome.

## Building

MinGW-w64 (C++17). `build.bat` builds release (`build.bat`), debug (`build.bat debug`) or a single bitness (`build.bat 32`, `build.bat 64`) into `out\`. Set the MinGW paths at the top of the file. No external libraries; Windows interfaces used: Registry, Service Control Manager, local security policy (`LsaAddAccountRights`), Task Scheduler (`schtasks`), Shell (`IShellLink`), `WinVerifyTrust`; `wintrust`, `crypt32`, `bcrypt`, `winhttp` and `comdlg32` are loaded on demand.

## Predecessors and thanks

StartupLens is a new development, inspired by the Total Commander plugins Startups and Services2 by Dalai. Thanks to Dalai for the groundwork and the kind consent to this implementation.

## License

MIT · Native2904
