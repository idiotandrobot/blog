---
title: PowerShell Set File Permission Inheritance
gist: ac4114bae3fca94233b30e11bdeb9351
tags:
- PowerShell
- NTFS
links:
- [Get-Acl, https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-acl]
- [ObjectSecurity.SetAccessRuleProtection Method, https://learn.microsoft.com/en-us/dotnet/api/system.security.accesscontrol.objectsecurity.setaccessruleprotection]
- [Set-Acl, https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-acl]
- [icacls, https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls]
---
Change file permission inheritance via PowerShell. Can also use `icacls.exe <filename> /inheritance:e` from the command prompt.
