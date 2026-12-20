# StartupLens – Version history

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
