The purpose of this page is to describe troubleshooting symptoms, resolutions, and known issues.

## Table of Contents

- [Able to log in and see mouse, but no desktop or taskbar](#able-to-log-in-and-see-mouse-but-no-desktop-or-taskbar)

***

## Able to log in and see mouse, but no desktop or taskbar

**Symptom:**

_You are able to successfully login as any user, but after the login sequence, you only see a mouse. There is no desktop, taskbar and you cannot open Task Manager to launch `explorer.exe`. You also see a message similar to the following in Windows Event Viewer:_

```
Log Name: Application 
Source: Microsoft-Windows-Winlogon 
Event ID: 4006 
Level: Warning 
User: N/A 
Computer: M1.Contoso.com 
Description: 
The Windows logon process has failed to spawn a user application. Application name: . Command line parameters: C:\Windows\system32\userinit.exe.
```

**Resolution:**

1. Booted into **Safe Mode**.
2. Run `lusrmgr.msc` and click **Groups**, then double-click **Users**.
    - Ensure the following users are members of this group (add them if not):
        - Authenticated Users
        - INTERACTIVE
3. Run `UserAccountControlSettings.exe`.
    - Move the slider bar down to **Never notify** and click **OK** to save the change.
4. Reboot the machine into **Normal** mode and verify the issue is resolved.

**References**

- [Blank Desktop on Windows Vista or Windows Server 2008](https://support.microsoft.com/en-us/kb/970879)
- [Flowdock Thread](https://www.flowdock.com/app/splc/it-support/threads/IanWOr2ps-m3sf2nWtTiHYP-PdY)

## atibtmon.exe Error on Windows Startup

**Symptom:**

_You receive an error with `atibtmon.exe Error` at startup on an HP 635 Windows 7 student laptop._

**Resolution:**

1. Right-click Battery
1. Select **Power Options**
1. Under **Plans shown on the battery meter**, next to the selected plan, click **Change plan settings**
1. Click **Change advanced power settings**
1. Scroll down in the list and expand **ATI Graphics Power Settings**
1. Expand **ATI Powerplay Settings**
1. For the **On battery** entry, change the option to **Maximize Performance**
1. Click **OK** to save the settings and close the Control Panel

You will no longer see the `atibtmon.exe` error after unplugging the AC cable.