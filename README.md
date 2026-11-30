# PC Scan Tool

**Website: [veikkali.github.io/PC-Scan-Tool](https://veikkali.github.io/PC-Scan-Tool/)** &nbsp;·&nbsp; **[Request access](https://github.com/veikkali/PC-Scan-Tool/issues/new?template=access-request.yml)**

A portable Windows 10/11 scan and repair kit. Run it from a USB stick or straight on your PC.
One click checks for malware, adware and browser hijacks, hidden autostarts, risky programs, weak security settings, outdated apps, system damage, disk health and junk.
**Nothing changes until you choose what to fix, and every fix can be undone.**

![PC Scan Tool main window](images/main-window.png)

## What it checks

| Scan | Looks for |
|---|---|
| **Malware** | Microsoft Defender quick or full scan |
| **Adware / hijack** | Browser policies, risky extensions, changed search engine, proxy, hosts file, unwanted programs |
| **Startup entries** | Run keys, startup folders, tasks, services, drivers, WMI, Winlogon and program hijacks |
| **Unsigned files** | Unsigned or badly signed programs, with a cloud check by Defender |
| **Running programs** | Unsigned programs running from user folders, internet connections |
| **Security settings** | Defender and its exclusions, firewall, UAC, SmartScreen, Secure Boot, BitLocker, RDP, SMBv1 |
| System files | Damaged Windows files (SFC + DISM) |
| Disk health | Drive health and file system |
| Updates | Pending Windows updates and outdated apps |
| Stability | Blue screens (and the driver behind them), freezes, graphics driver failures, crashes, disk and hardware errors |
| Junk & disk use | Temp files, caches, Recycle Bin, biggest folders |

All engines are built in, with no third-party downloads. They use only standard Windows features.

## How to use

1. Unzip and double-click **PCScanTool.exe**, then approve the Windows admin prompt.
2. Press **RUN ALL**, or **Run** next to a single scan.
3. Tick the findings you want fixed. They're sorted **Critical**, then **Recommended**, then **No Harm To Do**. Then press **Apply selected**.
4. **Actions Taken** shows what was done, and **Report** opens an HTML summary.

**Light or dark mode**: the sun/moon button (top right) switches it, or set Admin > Appearance to follow Windows.

**Admin** (top right): choose what RUN ALL includes, Defender Quick or Full, an optional VirusTotal key, and **Undo & quarantine** to restore anything.

A full guide (`HOW-TO-USE.txt`) is inside the download.

## Requirements

- Windows 10 or 11, 64-bit
- Admin rights
- Internet only for Defender cloud checks, updates and the optional VirusTotal lookups

## Get access

The download is private.
**[Request access](https://github.com/veikkali/PC-Scan-Tool/issues/new?template=access-request.yml)**: fill in the short form, and you'll get the link once approved.
Your request is visible on GitHub, so don't include personal details.

## Safety

- Scans only read. Fixes run only when you select them and confirm.
- A restore point is made first. Files are quarantined rather than deleted, startup items are disabled rather than removed, and settings are backed up, so everything can be undone in Admin.
- Keeps the PC awake while scanning, at low priority so the PC stays usable.
- Closing the app stops every scan and background process, even after a crash.
- A watchdog restarts stuck scans and cancels them (with a notification) after 3 stalls.
- PC Scan Tool does not replace an antivirus. Keep Windows Defender on.
