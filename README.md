# StartupLens

**See everything that starts with Windows, understand what it is, and switch it off safely, right inside Total Commander.**

![StartupLens in Total Commander: the six areas Startup, Services, Drivers, Explorer, System and Tasks, plus Search](images/01-overview.png)

Windows starts far more than the few programs in Task Manager's Startup tab. Services, drivers, Explorer add-ons, codecs, network and security modules and scheduled tasks all start along with it, and each one sits in its own corner of the registry or the file system. StartupLens collects them into one place and shows them as folders in Total Commander. Every entry tells you in plain words what it is, where it is stored, who made it and whether something about it looks wrong. You can switch it off and on again, delete it with a backup and bring it back later.

**At a glance:** **six areas** in one plugin · **plain-language report** for every entry (F3) · **disable** without deleting, the way Task Manager does · **backup before every change**, restore with one key · **startup monitor** that reports new entries · **search** across all areas · **services** start, stop, edit and create · **signature and VirusTotal** check · **dependencies** of services as a folder · **Total Commander's colours**, light and dark · 32 and 64 bit · English, German, Russian, Ukrainian, Danish, French

Version 2.0.0 · Windows 7 or newer · Total Commander 32 or 64 bit (tested with Total Commander 64 bit on Windows 11) · MIT License

**Installation:** open `StartupLens-2.0.0.zip` in Total Commander and confirm the installation. StartupLens then appears in the Network Neighborhood (`\\\`). That is all.

---

## Contents

1. [What actually starts with Windows?](#1-what-actually-starts-with-windows)
2. [A first look](#2-a-first-look)
3. [Reading the list: icons and columns](#3-reading-the-list-icons-and-columns)
4. [Understanding an entry: report and properties](#4-understanding-an-entry-report-and-properties)
5. [Disabling and enabling](#5-disabling-and-enabling)
6. [Deleting and bringing back](#6-deleting-and-bringing-back)
7. [Searching, and following dependencies](#7-searching-and-following-dependencies)
8. [The startup monitor](#8-the-startup-monitor)
9. [Working together with TaskPlan and EvtList](#9-working-together-with-taskplan-and-evtlist)

[Reference](#reference): keys · settings · columns · folders · files · languages · building · thanks · license — [Version history](CHANGELOG.md)

---

## 1. What actually starts with Windows?

Think of Windows starting up like a theatre before the curtain rises. The actors you see on stage are the programs in the taskbar. But long before that, the stage crew has been at work: lights, sound, curtain motors. In Windows that crew is made up of services and drivers. On top of that come helpers that only step in when a particular scene is played, such as an Explorer add-on that runs when you right-click a file.

StartupLens sorts this crowd into six areas:

| Area | What lives there | Everyday example |
|---|---|---|
| **Startup** | Programs that start when you log on: Run keys, the Startup folder, RunOnce, Active Setup, Winlogon and other logon locations | Dropbox, a printer's tray icon, an updater |
| **Services** | Programs without a window that Windows runs in the background, often before anyone logs on | Print Spooler, a backup service, a VPN client |
| **Drivers** | Code that talks directly to hardware and the file system | Graphics card, file system filter of an antivirus |
| **Explorer** | Add-ons that Explorer loads: context menu entries, icon overlays, property pages | "Open with Code", the green tick of a cloud folder |
| **System** | Modules Windows loads deep inside: codecs, network providers, security packages, print monitors | A video codec, an LSA package of a password manager |
| **Tasks** | Jobs of the Task Scheduler, at logon, at startup or by the clock | Nightly update check, a backup at 3 a.m. |

Why does this matter? Most entries are harmless and useful. But each one costs a little start time and memory, some are left behind by programs you uninstalled long ago, and a few are exactly where unwanted software likes to hide. StartupLens does not judge for you. It shows what is there and explains it, so that you can decide.

A real case: a Python installer left an entry in RunOnce that came back after every restart. RunOnce means "start once at the next logon"; Windows deletes the value before it starts the program. If it reappears, a program has written it again, often an installer that wants to continue after a restart. StartupLens shows such an entry, where it is stored and which file it calls, and the inventory remembers when it was first seen.

## 2. A first look

Open `\\\` in Total Commander and enter StartupLens. The main folder shows the six areas, the folder Entry creation (see [chapter 5](#5-disabling-and-enabling)) and the Search folder. Each area has the same set of subfolders, so once you know one area you know them all:

| Folder | Content |
|---|---|
| **All** | Every entry of the area |
| **Flagged** | Entries with an error or warning, for example a missing file or a bad signature |
| **Missing target** | Entries that point to something that is no longer there: a missing program file, a missing class, or a Task Manager switch without its entry |
| **Enabled / Disabled** | Entries that are switched on / switched off |
| **Deleted** | Entries you deleted with StartupLens; they can be restored. This folder only appears when the area has backups |

![Services area: start type, state and hints at a glance](images/02-services.png)

Some areas have extra folders that fit their content:

| Area | Extra folders |
|---|---|
| Services | Automatic, Running, Stopped, Stopped with error (ended with an error code, or Automatic and never started) |
| System | Codecs, Network, Security, Printing |
| Tasks | At logon or startup, Scheduled |

A folder with nothing to do in it, for example Missing target when every target exists, is shown in grey and is really empty.

Entries of Windows itself are shown from the start. The **filter** (<kbd>Ctrl+Enter</kbd> on the `[..]` line) hides them, or shows only Microsoft programs, only other programs, a certain state or a certain start type, each with a count. Hovering the mouse over `[..]` shows a short tooltip with these keys.

## 3. Reading the list: icons and columns

The icon in front of a name works like a road sign: each mark means exactly one thing.

| Mark | Meaning |
|---|---|
| Corner, bottom right | green = running, red = not running (services, drivers, startup programs, running tasks) |
| Frame (services, drivers) | blue = Manual, red = should run but does not, none = Automatic |
| Gear | Service or driver (the program icon would mostly be svchost) |
| Red prohibition sign | Switched off / disabled |
| Red question mark on white | Missing target |

The standard columns are Status, Start type, Hint, Signature, VirusTotal, Command and Location.

![Columns: Hint names only what stands out](images/03-columns.png)

The **Hint** column only names what stands out, in words: `Missing file`, `Entry missing`, `Class missing`, `Unquoted path`, `Bad signature`, `Not signed`, `Temp folder`. An empty hint is good news. Neutral facts such as "All users" or "Run once" are not hints; they are listed in the report.

**Signature** is checked by Windows itself (`WinVerifyTrust`), embedded signature first, then the Windows catalog. **VirusTotal** shows a result such as `0/74` only after you asked for it (see [VirusTotal](#signature-and-virustotal)). Browsing never sends anything anywhere.

More columns, such as PID, Service name, Risk, Trigger, Next run, Type, Kind and Area, are listed in the [reference](#columns).

## 4. Understanding an entry: report and properties

**F3** (or <kbd>Ctrl+Q</kbd>) opens a report in plain language: what the entry does, where it is stored, what is noticeable about it, details of the file, its signature, and the history of everything StartupLens has changed on it.

![F3 report: what it is, where it is stored, what stands out](images/04-report.png)

The report also reads what is not obvious. For an entry that starts `rundll32` it names the called function and checks in the file's export table whether that function exists, without loading the DLL. For a service running inside svchost it names the actual DLL.

**Alt+Enter** opens the properties window. All values can be selected and copied. For services the window has tabs: Overview with all values and buttons, plus General, Log on, Recovery, Dependencies and Privileges to edit, with OK, Cancel and Apply, like the Services console.

![Properties of a service: overview and edit tabs](images/05-properties.png)

## 5. Disabling and enabling

Disabling is the gentle way: the entry stays where it is, it just does not start any more. Like a light switch, the lamp stays on the ceiling. You can always enable it again.

- **Startup entries** use the same switch as Task Manager (`StartupApproved`), so both always show the same state. Entries parked by Autoruns or Startups are recognised as disabled.
- **Explorer extensions** are disabled with `Shell Extensions\Blocked`; Explorer notices after it restarts. "Restart Explorer" in the menu does that the way Task Manager does (open folder windows are closed); after switching an extension StartupLens asks whether to do it now.
- **System entries** are moved into a `StartupLensDisabled` subkey at the same place, like Autoruns does.
- **Tasks** are disabled in the Task Scheduler.
- **Services** are switched by their start type: Automatic, Automatic (delayed), Manual, Disabled. Start, stop and restart work directly in the list.
- **Drivers** only as far as Windows itself allows, in three steps. Third-party drivers with start type Manual can be started and stopped. The start type can be changed; for drivers of Windows and for Boot, System and Automatic drivers StartupLens warns first, and it always saves a `.reg` backup. Windows does not stop a driver while its device is using it; StartupLens then says so and, if you like (setting), offers Device Manager, where the device itself can be disabled.

**Enter** (or a double click) does the obvious thing right now: a program starts, a service starts or stops, a task runs. Programs always start as the logged-on user, also from an elevated Total Commander; RunOnce entries ask first, Winlogon, SafeBoot and Explorer extensions are never started. Where nothing can run, Enter opens the action menu with everything you can do with the entry. **Ctrl+Enter** (once "Keys on entries" is switched on in the settings) changes what happens in future: enable or disable, or the start type. The earlier Enter choices (always the menu, enable/disable directly) stay in the settings. Entries of all users need administrator rights; StartupLens asks once (UAC) for all selected entries. Windows' own entries ask a second time before anything is changed.

StartupLens never goes beyond administrator rights. Services with Windows start protection, such as WinDefend, cannot be changed even as administrator; StartupLens shows them greyed out and says why.

**New entries:** choose "New entry…" in the menu, or copy a program into Startup › All. "Location" says where the entry goes; it can start right away or after a delay of 30 seconds up to 5 minutes. Delayed entries become tasks in the folder `\StartupLens\` of the Task Scheduler.

**Entry creation** in the main folder is the quick way without a dialog. Each folder in it is one place where Windows looks for startup entries: Run, Run once, Run once Ex, Run services and StartUp for all users, and under User the places of the current user. Copy a program (F5) into one of them and the entry is created there. The program itself stays where it is; think of a guest list, the name is written down but nobody moves in. Several files need only one UAC prompt. Each folder also shows what is already there.

**Moving an entry:** change "Location" in the edit window (<kbd>Alt+Shift+Enter</kbd> or right-click › Edit). StartupLens saves a backup first, and a disabled entry stays disabled.

## 6. Deleting and bringing back

Deleting is for leftovers, such as the entry of a program that is long gone. Before every delete or change, StartupLens saves a backup next to its INI: registry entries as `.reg`, shortcuts as a copy, tasks as `.xml`. F8 or Del asks one question that names what will really be deleted. If deleting fails, the backup that was just made is thrown away again.

![Deleted folder: everything deleted with StartupLens, ready to restore](images/06-deleted.png)

Deleted entries appear in the **Deleted** folder of their area. "Restore" puts them back exactly as they were. F8 in Deleted moves the backup to the recycle bin. A backup made on another PC asks before it is restored. Tasks that store a password for their account are brought back by the Windows Task Scheduler (Import Task), because only it asks for the password; StartupLens opens it and puts the path of the backup on the clipboard.

Every change is a line in `StartupLens_changes.log`. The report shows the lines of an entry under HISTORY. The inventory (`StartupLens_inv_<computer>.ini`) remembers when an entry was first seen, changed or removed. Windows itself does not record when a startup entry was created.

## 7. Searching, and following dependencies

Sometimes you know a name but not where it hides. Is the updater of a program a startup entry, a service, a task, or all three? The **Search** folder looks in all areas at once.

![Search: one term, hits from every area, the Area column tells where](images/07-search.png)

- Enter on **New search …** opens the search field. Several words must all appear; upper and lower case do not matter.
- Searched are name, command line, program, location, publisher and service name. Drivers are only included if you switch that on in the settings, because there are many of them and almost all belong to Windows.
- The result opens as a folder, by default in a new tab (setting "Open in", with or without activating the other panel). With exactly one hit StartupLens jumps straight to the entry in its own area (Area › All), with the cursor on it. Every hit can be used like in its own area: report, properties, enable/disable, delete.
- The last 10 searches stay as folders under Search, also after a restart of Total Commander. <kbd>F7</kbd> in Search creates a search directly, <kbd>F8</kbd> removes it from the list. Removing a search never deletes an entry.

**Dependencies.** A service often needs other services, and others need it. Before you switch off a service, it helps to know who relies on it. <kbd>Ctrl+Shift+Enter</kbd> on a service shows what it depends on, with <kbd>Alt</kbd> added the services that need it. How the answer is shown is your choice in the settings:

| Setting | What happens |
|---|---|
| Menu | A menu lists the dependencies; choose one to jump to it |
| Select, cursor to the first / cursor stays | The dependencies in the current folder are selected |
| Folder in Search | A folder such as `RpcSs is needed by` opens under Search, with all of them from every area, already selected |

![A dependency folder: every service that needs RpcSs](images/08-dependencies.png)

The dependency folder is recomputed each time it is opened and stays in the list of recent searches.

## 8. The startup monitor

Programs like to add themselves to startup without asking. The monitor works like a doorbell: while Total Commander is running, it reports when a new entry appears in Run, RunOnce, the policies or the Startup folders, or when one is changed there. It is off by default; you switch it on in the settings, tab **Monitor**.

- The message comes as a window, a sound or both. You choose the sound from `Windows\Media` and how long the window stays (5, 10 or 30 seconds, or until OK).
- **Show** jumps to the entry, **Disable** switches it off right away.
- At start the monitor also reports, once, what was added or changed **since last time**, while Total Commander was closed. This can be switched off.
- What you change yourself in StartupLens is not reported.

**Start together with Total Commander.** Total Commander loads a file system plugin only when you open it, so the monitor normally begins when you enter StartupLens. With the plugin **Autorun** it starts right away. Add this line to `autorun.cfg`:

```
LoadLibrary /U "%COMMANDER_PATH%\plugins\WFX\StartupLens\StartupLens.wfx" StartupLensAutostart
```

`/U` matters: Autorun lets go of the file again, so that updates work.

**Button in the button bar.** One click switches the monitor on or off:

| | |
|---|---|
| Command | `rundll32.exe "%COMMANDER_PATH%\plugins\WFX\StartupLens\StartupLens.wfx64"` |
| Parameters | `WatchToggle` |

With 32-bit Total Commander use `StartupLens.wfx`. `WatchToggle on` and `WatchToggle off` set one state.

**Before updating StartupLens**, switch the monitor off. While it runs it uses the plugin file, and Total Commander cannot replace it.

## 9. Working together with TaskPlan and EvtList

StartupLens shows tasks, but it does not edit them. "Edit" on a task opens **TaskPlan** (a Total Commander plugin for the Task Scheduler) with the cursor on that task, if TaskPlan is installed; otherwise the Windows Task Scheduler opens with the task path on the clipboard. TaskPlan in turn can jump back to the same task in StartupLens.

**Why did a service fail?** Enter on a service with a problem opens the menu, with "Why? Show error message" at the top. StartupLens then reads the Windows System log and shows the entries for this service with time, event number and the text from Windows. It also recognises services whose program Windows could not even start. This works without any other plugin.

**EvtList**, from the same author, shows the Windows event logs as folders in Total Commander. "Show in EvtList" jumps to exactly that event, so that you can see what else happened around it. **This jump needs EvtList 0.9.4 or later**; older versions do not know it.

---

## Reference

### Keys

Total Commander passes only Enter and Alt+Enter to a file system plugin. For the other keys StartupLens watches the two file lists with a Windows hook for the Total Commander thread only, and acts only inside StartupLens. Every other key goes to Total Commander unchanged. <kbd>Alt+Shift+F1</kbd> (changeable in the settings) opens a window with all keyboard shortcuts that are active right now.

| Key | Action |
|---|---|
| <kbd>Enter</kbd> / double click | Run now (program, service start/stop, task), otherwise the action menu (setting Operation › Enter) |
| <kbd>Alt+Enter</kbd> | Properties window |
| <kbd>F3</kbd> / <kbd>Ctrl+Q</kbd> | Report |
| <kbd>F5</kbd> into Startup › All | New entry from an `.exe`, `.lnk` or script |
| <kbd>F5</kbd> into a folder of Entry creation | New entry in exactly this place, without a dialog |
| <kbd>F7</kbd> / <kbd>F8</kbd> in Search | New search / remove a search from the list |
| <kbd>F8</kbd> / <kbd>Del</kbd> | Delete with backup |
| <kbd>Alt+Shift+F1</kbd> | Window with all keyboard shortcuts |
| <kbd>Alt+Enter</kbd> or <kbd>Ctrl</kbd>+right-click on `[..]` | Settings |
| <kbd>Ctrl+Enter</kbd> or <kbd>Ctrl</kbd>+click on `[..]` | Filter |

Keys on entries are off by default (setting Operation › Keys on entries). Switched on:

| Key | Action |
|---|---|
| <kbd>Ctrl+Enter</kbd> | Service or driver: start type menu; other areas: enable/disable |
| <kbd>Shift+Enter</kbd> | Open location: registry key, Startup folder, task |
| <kbd>Ctrl+Shift+Enter</kbd> | Dependencies of a service or driver (with <kbd>Alt</kbd>: needed by) |
| <kbd>F8</kbd> / <kbd>Del</kbd> | One question of StartupLens that names what is deleted |

"Swap Ctrl+Enter and Shift+Enter" exchanges the first two. In menus, <kbd>Space</kbd> works like Enter.

**Properties window:**

| Key | Action |
|---|---|
| <kbd>Space</kbd> | Switch on/off, or start/stop a service |
| <kbd>F4</kbd> / <kbd>Alt+Shift+Enter</kbd> | Edit (services: tab General) |
| <kbd>Ctrl+T</kbd> | Start type |
| <kbd>Ctrl+R</kbd> | Restart service |
| <kbd>Ctrl+D</kbd> | Jump to a dependency |
| <kbd>Ctrl+G</kbd> | Open location |
| <kbd>F3</kbd> | Report |
| <kbd>F8</kbd> / <kbd>Del</kbd> | Delete |
| <kbd>Alt+Enter</kbd> | Windows file properties |
| <kbd>Shift+F10</kbd> | Full menu |
| <kbd>Esc</kbd> | Close |

### Action menu

| Group | Items |
|---|---|
| Act | Run now · Enable/Disable · Start · Stop · Restart · Start type › · Log on as › · Edit · Restart Explorer · Add quotation marks · Delete · Copy › (command line, program, location, name, service name, CLSID) · Restore / Delete backup (in Deleted) |
| Learn | Properties · Report · Open program folder · Open location · Services console · Search the web |
| General | New entry (Startup) · New service (Services) · Open change log |
| VirusTotal › | Open page · Get file status · Get status of all |

### Services

**Edit and create.** <kbd>F4</kbd> or "Edit…" opens the service window on its edit tabs; "New service…" in the Services menu creates a service in its own process.

| Tab | Settings |
|---|---|
| General | Service name (new service only), display name, description, program with arguments, start type |
| Log on | Local System, Local Service, Network Service, or an account with password; StartupLens grants "Log on as a service" like the Services console |
| Recovery | Actions on first, second and later failures, reset count, delay, also on stop with error |
| Dependencies | Depends on (one per line, groups with `+`), needed by (read only) |
| Privileges | Required privileges; this can only restrict a service, never give it more rights |

Only what changed is written, after a `.reg` backup of the whole service key. Actions that need administrator rights run through an elevated helper (`rundll32 StartupLens.wfx64,SvcHelper`) with one UAC prompt. Passwords for the helper are encrypted with Windows DPAPI and the helper file is deleted right away. Templates of per-user services (e.g. `WpnUserService`) offer the start type, which takes effect at the next logon.

### Other logon locations

| Location | Key |
|---|---|
| Active Setup | `HKLM\SOFTWARE\Microsoft\Active Setup\Installed Components\*` `StubPath` (64 and 32 bit) |
| Winlogon | `...\Windows NT\CurrentVersion\Winlogon` `Userinit`, `Shell`, `Taskman`, `AppSetup`, `VmApplet` |
| Windows | `...\Windows NT\CurrentVersion\Windows` `Load`, `Run`, `IconServiceLib` |
| RunServices, RunServicesOnce, RunOnceEx | `...\CurrentVersion\` (HKLM 64/32 bit, HKCU) |
| Terminal Server | `...\Terminal Server\Install\...\Run`, `RunOnce`, `RunOnceEx`; RDP `StartupPrograms`, `InitialProgram` |
| Policy Shell | `...\CurrentVersion\Policies\System` `Shell` |
| Logon script | `HKCU\Environment` `UserInitMprLogonScript` |
| SafeBoot | `HKLM\SYSTEM\CurrentControlSet\Control\SafeBoot` `AlternateShell` |

These have no off switch, but can be deleted with a backup. Values Windows needs to start (Winlogon `Shell`/`Userinit`, `AlternateShell`, `IconServiceLib`, RDP `StartupPrograms`) are never deleted.

### Signature and VirusTotal

With your own VirusTotal API key (Settings), "Get file status" shows how many scanners report a file. Only the SHA-256 is sent, never the file. "Get status of all" queries the files of an area in the background, one every 15 seconds (free key: 4 per minute, 500 per day).

### Settings

<kbd>Alt+Enter</kbd> on `[..]` in any StartupLens folder, on StartupLens in `\\\`, or the line "Settings" in the main folder. Hover a label for its explanation. The windows use the colours of Total Commander's file list and follow its dark mode. File: `StartupLens.ini` in the plugin folder. The settings have the tabs General, Operation, Internet, Messages and Monitor. Tooltips use Total Commander's tooltip font (`FontNameTip`, `FontSizeTip`, `FontWeightTip`, `FontCharsetTip` in the resolution section of `wincmd.ini`), otherwise its dialog font.

| Key | Values |
|---|---|
| `Enter` | `run` (default) = run now, otherwise the menu; `menu` = action menu; `toggle` = enable/disable; `quick` = enable/disable, services get a short menu |
| `EntryKeys` | `1` = keys on entries (Ctrl+Enter, Shift+Enter, Ctrl+Shift+Enter, own delete question); default `0` |
| `SwapEnterKeys` | `1` = swap Ctrl+Enter and Shift+Enter |
| `DependencyMode` | `menu` (default), `select` (cursor to the first), `selectstay` (cursor stays), `folder` (folder under Search) |
| `KeysWindowKey` | Key for the shortcut window, default `Alt+Shift+F1`; empty = none. The settings warn if the key is already used |
| `KeysWindow`, `KeysWindowSize_<language>` | Position of the shortcut window, and its size if you changed it with the mouse; without it the window fits its content. Delete the line to go back |
| `SearchDrivers` | `1` = Search includes drivers; default `0` |
| `DriverDeviceManager` | `1` = when Windows refuses to stop a driver, offer Device Manager; default `0` = only the explanation |
| `SearchRecent` | The last 10 searches, kept by StartupLens |
| `InfoTooltip` | `0` = short messages as a window (default), `3`/`5`/`10` = as a tooltip for N seconds |
| `ShowTooltip` | `1` = tooltip over `[..]` (default) |
| `ShowSettingsEntry` | `1` = line "Settings" in the main folder (default) |
| `DialogColors` | `1` = own windows in Total Commander's colours (default), `0` = Windows colours |
| `StartupWatch` | `1` = startup monitor on; default `0` |
| `WatchSinceLast` | `1` (default) = at start, also report what changed since last time |
| `WatchWindow`, `WatchSeconds` | `1` (default) = message window; it closes after N seconds (default `10`), `0` = only with OK |
| `WatchSound`, `WatchSoundFile` | `1` (default) = play a sound; a `.wav` in `Windows\Media` or a full path, empty = Windows sound |
| `Icons` | `program` = program icons with corner and frame, `lamp` = traffic lights |
| `Columns` | Columns of the default view |
| `OpenIn` | Where jumps and searches open: `newtab`, `othernewtab`, `other`, `same` |
| `ActivateOther` | `1` (default) = Open in the other panel also activates it; `0` = it stays in the background |
| `JumpWidthRegistry`, `JumpWidthFolder`, `JumpWidthTaskPlan` | Width of the target side after a jump: `keep`, `50`, `100` |
| `RegistryPlugin`, `RegistryPluginPath` | `1` = open registry keys in Total Commander's Registry plugin (default `\\\Registry\`), `0` = Registry Editor |
| `Inventory` | `1` = keep the inventory |
| `Search`, `SearchUrl` | Web search: `google`, `duckduckgo`, `bing`, `startpage`, `ecosia`, `custom` (`SearchUrl` with `%s`) |
| `Language` | Empty = like Total Commander, or `eng`, `deu`, `rus`, `ukr`, `dan`, `fra` |
| `VirusTotalKey` | Your VirusTotal API key |

### Columns

The plugin has one default view for all folders; `Columns=` in the INI changes it after a restart of Total Commander. A Total Commander custom column view can use any field under "Plugin › StartupLens":

`Status`, `Hint`, `Command`, `Program`, `Location`, `Type`, `Kind`, `Area`, `DisabledBy`, `DisabledSince`, `KeyChanged`, `Publisher`, `Version`, `FirstSeen`, `Created`, `Origin`, `Scope`, `Signature`, `VirusTotal`, `StartType`, `ServiceName`, `State`, `Trigger`, `NextRun`, `LastRun`, `LastResult`, `Risk`, `PID`

`Type` is the group (for example Run key, Service, Task), `Kind` the exact place within it. `Area` names the area an entry belongs to and is most useful in Search. `State` sorts as `1 Problem` … `6 Disabled`. `Risk` (`1 High` … `4 Windows`) is a cautious estimate from signature, place, script hosts and VirusTotal, given in words because a percentage would pretend a precision it does not have.

### Files

| File | Content |
|---|---|
| `StartupLens.ini` | Settings |
| `StartupLens_inv_<computer>.ini` | Inventory, one per computer |
| `StartupLens_changes.log` | Change log, with the computer on every line |
| `StartupLens_backup\` | Backups before deleting and changing |
| `StartupLens_disabled\` | Shortcuts that versions before 2.0 moved away when switching them off. They stay visible as disabled; enabling puts them back into the Startup folder |
| `StartupLens_watch_<computer>_<user>.txt` | What the monitor saw last; deleted when you switch it off |

### Languages

Folder `lang\`, one file per language, chosen by Total Commander's language file (`WCMD_DEU.LNG` → `deu.lng`). Missing texts come from English. A language change in Total Commander, also with `OPENLANGUAGEFILE`, takes effect when you enter the main folder of StartupLens again; folder names then appear in the new language (English names always work). The Russian, Ukrainian, Danish and French translations have not all been reviewed by native speakers; corrections are welcome.

### Building

MinGW-w64, C++17. `build.bat` builds release, `build.bat debug` a debug build, `build.bat 32` or `build.bat 64` a single bitness, into `out\`. Set the MinGW paths at the top of the file. No external libraries. Windows interfaces used: Registry, Service Control Manager, local security policy, Task Scheduler (`schtasks`), Shell, `WinVerifyTrust`; `wintrust`, `crypt32`, `bcrypt`, `winhttp` and `comdlg32` are loaded only when needed.

### Predecessors and thanks

StartupLens is a new development, inspired by the Total Commander plugins Startups and Services2 by Dalai. Thanks to Dalai for the groundwork and the kind consent to this implementation, and to AntonyD and Fla$her for many careful tests and ideas.

### License

MIT · Native2904
