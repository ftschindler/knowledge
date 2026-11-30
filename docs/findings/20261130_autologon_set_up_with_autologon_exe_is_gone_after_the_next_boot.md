---
type: Finding
title: Autologon set up with Autologon.exe is gone after the next boot
description: The unattend file behind the install leaves an AutoLogonCount that Autologon.exe does
  not reset, and once earlier logons have spent it, the next boot logs nobody on and deletes the new
  settings with the old.
tags:
- finding
- windows
- autologon
- sysinternals
- vagrant
status: stable
stale_after: '2027-05-30'
generated:
  by: opencode/claude-opus-5.5
  at: '2026-11-30T10:00:00+01:00'
sources:
- id: box-autounattend
  resource: https://github.com/gusztavvargadr/packer/blob/master/src/windows/vagrant/Autounattend.xml
  title: 'gusztavvargadr/packer: the Autounattend.xml behind its Vagrant boxes'
  last_modified: '2026-11-30'
---
Sysinternals `Autologon.exe` checks the password, writes the autologon settings and exits without
complaint. The next boot still stops at the sign-in screen. Afterwards the Winlogon key,
`HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon`, holds no `AutoAdminLogon`,
`DefaultUserName` or `DefaultDomainName` at all. The values are not wrong; they are gone.

Observed on Windows 11 Enterprise Evaluation 25H2, build 26200, in a VM that
[windows-vm](https://github.com/ftschindler/windows-vm) provisions from the Vagrant box
`gusztavvargadr/windows-11` 2601.0.0.

## Cause

The box was installed from an unattend file that turns on autologon for `vagrant` with a
`LogonCount` of 2[^box-autounattend]. Windows Setup writes that as `AutoLogonCount` in the
Winlogon key, and every automatic logon counts it down. Provisioning reboots the VM at least twice
before its last step, so `vagrant` has spent both logons by the time that step sets up a different
account.

`Autologon.exe` writes the account, the domain and the password, and leaves `AutoLogonCount` at 0.
The next boot finds the count spent, logs nobody on and removes the autologon settings, the new
ones included.

Nothing records this as a failure. The Security log shows two automatic logons as `vagrant`, then
a successful logon as the new account from `Autologon.exe` itself, which is how it checks the
password. The boot after that logs no attempt for any user account, failed or otherwise.

## How to get past it

Delete `AutoLogonCount` when setting up autologon on a machine that an unattend file installed.
Without the value, autologon has no limit:

```powershell
$winlogon = "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon"
if (Get-ItemProperty -Path $winlogon -Name "AutoLogonCount" -ErrorAction SilentlyContinue) {
    Remove-ItemProperty -Path $winlogon -Name "AutoLogonCount"
}
```

Where the settings have already gone, run `Autologon.exe` again afterwards. With both done, the VM
logged the account on 11 seconds after a cold boot, and the settings were still in place after
that logon.

## What it is not

Not the password: the check `Autologon.exe` makes is a real logon, and it succeeded. Not Windows
11's passwordless setting either: `DevicePasswordLessBuildVersion` was 2 throughout, and autologon
works with it once the counter is gone. Not the 32-bit `Autologon.exe` writing to the
`WOW6432Node` view of the registry, since the same binary, run again, set up the autologon that
worked. And not the domain: `.` works for a local account.
