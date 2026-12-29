# Falls

Roblox Automatic PC Checker, made by Waffles

**[Download Falls.exe](../../releases/latest/download/Falls.exe)** for Windows 10 or 11

`Falls.exe` scans a Windows 10 or 11 PC for executors, cheat scripts, macros, changed fast flags and attempts to hide them. It saves a report to `C:\Users\<name>\Falls`, which OneDrive does not sync. It needs no install, changes nothing on the PC and sends nothing online.

## Using it

1. The player shares their whole screen, opens `Falls.exe` and clicks **Yes** when Windows asks for administrator rights. Falls won't start without them.
2. If the player normally uses a standard Windows account, the rights must be given to that account. Typing another account's password makes Falls read that account instead, and the report warns about it.
3. Tell the player what Falls reads (listed below) and get their agreement, because the window doesn't ask. Have them close Roblox and private chats, then press **Start**. It checks every folder on every drive.
4. When it finishes, press **Open report** and read it from the top. Check **What was checked** for anything incomplete. Watch live, because the report is a normal file that can be edited afterwards.

## What it reads

When Windows was started, restarted or shut down, programs that ran, file and folder names, script and text files, the contents of programs, PowerShell history, Windows and Defender logs, the Recycle Bin, Roblox accounts and logs, and file names in the memory of Windows' own processes. It doesn't read passwords, messages or browser files.

## If Windows or your antivirus warns you

Some antivirus engines flag Falls. It is new, unsigned, runs as administrator and reads the memory of Windows processes, which malware does too. Don't turn protection off to run it. The source code isn't public, so only run Falls if you trust where you got it, and only download it from this page.

The SHA-256 of each download is in its [release notes](../../releases/latest). To check yours:

```powershell
Get-FileHash .\Falls.exe
```

## Reading the levels

| Level | Meaning |
|---|---|
| Critical | A known executor has a run record, or a program contains executor code |
| High | Executor files, cheat scripts, or strong signs of cleanup |
| Medium | Macros, shared names, or traces without the file |
| Low | Context only |

No level is a verdict. Check the file path and time, and let the player explain.

## Keeping it current

The names were last checked against [weao.xyz](https://weao.xyz) on 29 Dec 2026. Falls never goes online, so it can't update them itself.

Executor names change often. Put new ones in `names.txt` next to the `.exe`, one per line, at least 4 letters.

## Comparing log times

The window stays simple, so log times are given on the command line. Run it from an administrator PowerShell, with times in UTC.

```powershell
.\Falls.exe --scan --deep --out C:\report.html --times "2026-11-20 23:17:56;2026-11-26 19:11:10"
```
