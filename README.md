# PC Scan Tool

A portable Windows 10/11 scan and repair kit. Run it from a USB stick or straight on your PC.
One click checks for malware, adware, bad startup entries, unsigned programs, system file damage, disk health and junk files.
**Nothing changes until you choose what to fix.**

![PC Scan Tool main window](images/main-window.png)

## What it checks

| Scan | Tool used | Looks for |
|---|---|---|
| Malware | Microsoft Defender | Viruses and threats (quick or full scan) |
| Adware / PUPs | Malwarebytes AdwCleaner | Adware, unwanted programs, browser hijacks |
| Startup entries | Sysinternals Autoruns | Leftover or suspicious auto-start items |
| Unsigned files | Sysinternals Sigcheck + VirusTotal | Unsigned or test-signed programs |
| System files | SFC + DISM | Damaged Windows files |
| Disk health | SMART + chkdsk | Drive wear and file system errors |
| Junk files | Built-in + WizTree | Temp files, caches, Recycle Bin, old downloads |

## How to use

1. Unzip and double-click **PCScanTool.exe**, then approve the Windows admin prompt.
2. On first start, click **Yes** to download the scan tools from their official sites. Each file's signature is checked.
3. Press **RUN ALL**, or **Run** next to a single scan.
4. Tick the findings you want fixed. They're sorted **Critical**, then **Recommended**, then **No Harm To Do**. Then press **Apply selected**.
5. **Actions Taken** shows what was done. A restore point is created before any system change.

**Admin** (top right): choose what RUN ALL includes, Defender Quick or Full, VirusTotal on or off, and update tools.

A full guide (`HOW-TO-USE.txt`) is inside the download.

## Requirements

- Windows 10 or 11, 64-bit
- Admin rights
- Internet connection on first start (tool download) and for VirusTotal checks

## Get access

The download is private.
**[Request access](https://github.com/veikkali/PC-Scan-Tool/issues/new?template=access-request.yml)**: fill in the short form, and you'll get the link once approved.
Your request is visible on GitHub, so don't include personal details.

## Safety

- Scans only read. Fixes run only when you select them and confirm.
- Removed startup entries are backed up, and a restore point is made first.
- Keeps the PC awake while scanning (the screen may still turn off).
- Closing the app stops every scan and background process, even after a crash.
- A watchdog restarts stuck scans and cancels them (with a notification) after 3 stalls.
- Third-party tools are downloaded from their official publishers and are not bundled.
- PC Scan Tool does not replace an antivirus. Keep Windows Defender on.
