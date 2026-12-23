# StartupLens – Version history

## 2.0.0

- **Entry creation:** new folder in the main folder. Each folder in it is a place where Windows looks for startup entries (Run, Run once, Run once Ex, Run services, StartUp, and the same for the current user under User). Copy a program into it and the entry is created there, without a dialog; the program stays where it is. Several files for all users need only one UAC prompt. Each folder also shows what is already there.
- **Location** in the edit window and for new entries: choose the place, an existing entry moves there. A backup is written first, a disabled entry stays disabled.
- **Startup monitor** (off by default, tab Monitor in the settings): reports new and changed startup entries while Total Commander runs, with a window, a sound or both; how long the window stays is adjustable. Buttons in the window: Show jumps to the entry, Disable switches it off. Changes made by StartupLens itself are not reported. At start it also reports, once, what was added or changed since last time, while Total Commander was closed (can be switched off). INI: `StartupWatch`, `WatchSinceLast`, `WatchWindow`, `WatchSeconds`, `WatchSound`, `WatchSoundFile` (any .wav from `Windows\Media`, chosen in the settings). To start it together with Total Commander, use the plugin Autorun: `LoadLibrary /U "...\StartupLens.wfx" StartupLensAutostart`. Switch the monitor off before updating StartupLens. A button in Total Commander's button bar can switch it on and off: command `rundll32.exe "%COMMANDER_PATH%\plugins\WFX\StartupLens\StartupLens.wfx64"`, parameters `WatchToggle` (32-bit Total Commander: `StartupLens.wfx`; `WatchToggle on` or `WatchToggle off` sets one state).
- **Why did the service fail?** In the menu of a service that ended with an error: "Why? Show error message" opens the entries of the Windows System log for this service, with time, event number and the text from Windows. If there is none, the last error code of the service is shown. "Show in EvtList" jumps to the event (EvtList 0.9.4 or later).
- **Failed start is recognised:** if Windows cannot even start the program of an automatic service, it leaves the exit code at 0, and the service looked finished. StartupLens now also reads event 7000 in the System log since Windows started; such a service counts as a problem and appears in "Stopped with error".
- With "Enter: starts/runs", Enter on a service with a problem opens the menu ("Why? Show error message" at the top) instead of starting it again.
- Drop-down lists are as wide as their longest text.
- Shortcut window: the last line is no longer cut off, and the keys of the properties window are marked as such.
- Shortcut window: opens exactly as large as its content in every language, with some space at the left and right edge. A size you drag yourself is remembered for that language.
- **Removed: setting "Without registry"** (`NoRegistry`). The place of a new entry is chosen when creating it, and shortcuts are switched off with the same switch as in Task Manager. Shortcuts already in the old drawer `StartupLens_disabled` stay visible and return to the Startup folder when enabled.
- **Folder "Orphaned" is now "Missing target"**, because everything in it points to something that is no longer there. Old paths (saved tabs, directory hotlist) keep working in every language.
- **Column Signature** is now filled for Windows files too. Total Commander asks for them in the background, the results are remembered in the inventory. Before, only F3 checked them.
- Clearer texts for protected services, privileges, the line Settings, script code and drivers. Russian texts revised.
- **Settings in tabs:** General, Operation, Internet, Messages, Monitor.

Everything below under 1.9.1 is part of 2.0.0; 1.9.1 was not released.

## 1.9.1

- **Enter runs now:** new default for Enter. A program starts, a service starts or stops, a task runs; where nothing can run, the action menu opens. Ctrl+Enter changes what happens in future (enable/disable, start type). The earlier Enter choices stay in the settings (`Enter=run|menu|toggle|quick`).
- **Run now** in the menu of startup entries (Run, RunOnce with a question first, policies, Startup folder). The program always starts as the logged-on user, also from an elevated Total Commander. Winlogon, SafeBoot and Explorer extensions are never started.
- **Drivers in three steps**, only what Windows itself allows: third-party drivers with start type Manual can be started and stopped; the start type of a driver can be changed, with a warning for Windows, boot, system and automatic drivers and a `.reg` backup first; boot and system types are shown, not offered. If Windows refuses to stop a driver because its device is using it, StartupLens says so in plain words and can offer Device Manager (`DriverDeviceManager=1`).
- **Restart Explorer** like Task Manager (Restart Manager): in the menu of Explorer extensions and as a question after switching one. Works from an elevated Total Commander too; Explorer comes back as the normal user. Open folder windows are closed, as with Task Manager.
- **Search with exactly one hit** jumps straight to the entry in its area (Area › All), with the cursor on it.
- New setting **Activate other panel** for Open in (`ActivateOther`, default on).
- **Tooltips use Total Commander's tooltip font** (`FontNameTip`, `FontSizeTip`, `FontWeightTip`, `FontCharsetTip` of the resolution section, following `RedirectSection`), otherwise its dialog font.
- Same words everywhere: **Enable / Disable** in menus, filter, log and report, matching the folders Enabled / Disabled.
- Settings: fields and lists aligned on one grid with the same height and border; the hotkey field and the shortcut window follow Total Commander's colours, light and dark.
- Shortcut window: keys right-aligned, with a thin dividing line.
- Prohibition sign larger (55 % of the icon).
- Fixed: the border of the default button was thinner on the left and top than on the right and bottom.

## 1.9.0

- **Search across all areas:** new folder Search in the main folder. "New search …" opens a search field; the hits from every area appear as a folder, by default in a new tab (setting Open in). Several words must all appear; searched are name, command line, program, location, publisher and service name. Drivers only with the setting `SearchDrivers=1`.
- The last 10 searches stay as folders, also after a restart of Total Commander (`SearchRecent`). F7 in Search creates a search, F8 removes it from the list. Removing a search folder never deletes an entry; deleting a whole folder never deletes the entries inside it.
- **Dependencies as a folder:** new choice "Folder in Search" for `DependencyMode` (`folder`). Ctrl+Shift+Enter opens `<service> depends on`, with Alt `<service> is needed by`: services and drivers from every area, already selected.
- New column **Area**.
- Own icons for Search (magnifier).
- A language change in Total Commander (also with `OPENLANGUAGEFILE`) takes effect as soon as the main folder of StartupLens is entered again, without restarting Total Commander. Unless a fixed language is set in the settings.
- RunOnce entries explain that Windows deletes the value before the start, and that a program created it again if it reappears (often an installer).
- Errors of the Task Scheduler show what `schtasks` itself says (e.g. "Access denied") instead of only its exit code.
- Restoring a task that stores a password for its account opens the Task Scheduler for "Import Task" (only it asks for the password), with the path of the backup on the clipboard.
- Fixed: when deleting failed (e.g. access denied, UAC cancelled), the backup stayed and the entry showed up in Deleted although it still existed. The backup is now thrown away again.

## 1.8.1

- **Type and Kind separated:** the column and line Type always show the group; the new column and line Kind show the exact kind of location.
- DllInstall entries show the correct call `DllInstall(TRUE, L"U")` plus the equivalent `regsvr32.exe /s /n /i:U <dll>`.
- **Dependencies:** selecting them works through Total Commander's own "load selection from clipboard" (the clipboard is restored afterwards) and never changes the folder. New choice "Select, cursor stays" (`selectstay`). Missing targets are named in a message.
- **Shortcut window** (Alt+Shift+F1, key changeable in the settings, with a warning if the key is already taken): all keys that are active right now.
- Option to swap Ctrl+Enter and Shift+Enter (`SwapEnterKeys`). Space in menus works like Enter.
- Prohibition sign grows with the icon size. Own windows: text colour derived from the background, fields and borders from Total Commander's colours.
- All empty subfolders are shown in grey.
- Thumbnail view shows program icons at once.
- Fixed: crash after the plugin was unloaded (tooltip subclass), deleted tasks landed in Startup › Deleted, empty folders could not be entered in the debug build.

## 1.8.0

- **One service window (Alt+Enter):** tab Overview plus the edit tabs General, Log on, Recovery, Dependencies, Privileges, with OK / Cancel / Apply. F4, "Edit…" and Alt+Shift+Enter open it on General; Ctrl+T jumps to the start type. Services with start protection: edit tabs greyed out.
- **Own windows in Total Commander's colours:** Settings, Filter, Edit and the service window take the colours of the file list, light and dark (`DialogColors=0` switches this off).
- **Tooltips like Total Commander's:** colours of Configuration › Colours › Tooltip (`HintBackground`, `HintForeground`, `HintBorder`); without them the yellow Windows info colour.
- **Short messages as a tooltip** under the current line instead of a window (`InfoTooltip`). Questions and errors stay windows.
- **Dependencies:** Ctrl+Shift+Enter can select all targets in the list (`DependencyMode`); with Alt the services that need this one.
- **Registry jump to the value** in the Registry plugin (also `[colon]`, `[bslash]`, `[dot]` names from `registry_vk.ini`). A 32-bit Total Commander opens the 64-bit Registry Editor.
- **Folders Enabled / Disabled** in all areas.
- **Icons:** smaller corner from 24 px with a soft edge; running service with start type Disabled = green corner plus contrast frame.
- **Templates of per-user services** offer the start type.
- Keys that do nothing say why instead of going silently to the command line.
- **Report:** rundll32 and Active Setup entries show the called function and whether it exists in the file; Active Setup `ShellComponent`; DLL paths without quotation marks recognised.

## 1.7.0

- Keys and mouse on `[..]`: settings, filter window, tooltip with the keys (Windows hook on the Total Commander thread only).
- Filter window (origin, state, start type, with counts) instead of the line with hidden Windows entries.
- Icons: corner, gear and frame; startup programs show whether they run; column PID.
- Keys on entries (`EntryKeys`): Ctrl+Enter, Shift+Enter, Del/F8 with an own question.
- Services: edit and create (tabs General, Log on, Recovery, Dependencies, Privileges), "Log on as a service" for own accounts, start protection shown with its reason, jump to dependencies (Ctrl+Shift+Enter, Ctrl+D).
- Tasks: "Edit" opens TaskPlan with the cursor on the task, otherwise the Task Scheduler; TaskPlan can jump back.
- (1.5 and 1.6 were never released.)

## 1.4.0

- New areas System (codecs, network, security, printing, Known DLLs) and Tasks.
- Explorer › All lists all Explorer extensions, switched with `Shell Extensions\Blocked`.
- Per-user service templates, column Risk, field Origin, "Disabled by", installed programs from Apps & Features.
- Folders also reachable by their English names (jumps from TaskPlan).
- Width of the target side per jump target.

## 1.3.0 – 1.3.1

- Properties window with keys, service details and start type choice; menu in groups; traffic-light icons as an option.
- Column State, exit codes, prohibition sign and question mark icons, grey empty task folders, quick menu on Enter.
- More logon locations (VmApplet), Active Setup `IsInstalled=0` shown as Off.

## 1.0.0 – 1.2.0

- 1.0: languages Russian, Ukrainian, Danish, French; drivers and orphaned Explorer extensions as areas.
- 1.1: further logon locations (Active Setup, Winlogon …), column Location, inventory per computer.
- 1.2: column Start type, location in Total Commander's Registry plugin, setting Enter switches, setting Open in.

## 0.1 – 0.7

- Startup entries, switched with Task Manager's switch; delete with backup and restore; change log; new entries and delayed start through the Task Scheduler; setting Without registry; signature, SHA-256 and VirusTotal; services.
