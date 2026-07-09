# Essential Eight Assessment Course Notes

## Exam

|Item|Detail|
|---|---|
|Pass mark|80%|
|Questions|60|
|Format|Multiple choice|
|Largest section|Application Control|
|Components|Theory, case study, practical|

### Tool/context note

- `e8MVT` and `AS***` tools/scripts should only be run in **user context**.
- Do **not** run them as administrator.
- WSUS may report inaccurate OS patching status because it can show updates as **deployed** even if they have not actually been **applied**.

---

# Day 1

## Essential Eight background

- Essential Eight spreadsheet maps back to **Strategies to Mitigate Cyber Security Incidents**, originally from around **2010**.
- The Essential Eight maturity model is used by different frameworks and standards to specify required maturity levels.

## Standards and required maturity levels

|Standard/framework|Notes|
|---|---|
|PSPF|Requires Level 2 for relevant controls|
|DISP|Requires Level 2 for relevant controls|
|SOCI|Requires Level 1|
|IS18|Requires Level 1|

> **Confirm:** What exactly is IS18 and how it applies in this context.

## Reporting

Instructor note: the slides are not very useful; use the actual report template.

Download path:

```text
cyber.gov.au > Essential Eight Assessment Process Guide > Essential Eight Assessment Report Template
```

## Scope

- Single-app deployments are generally out of scope.
    
- Examples:
    
    - Teams Rooms
    - Kiosks
    - Other single-purpose devices or deployments


---

# Multi-Factor Authentication

## MFA factors

|Factor|Meaning|Notes|
|---|---|---|
|Something you have|Device, token, security key, smart card, passkey|Preferred for higher maturity|
|Something you know|Password, PIN|Not sufficient by itself|
|Something you are|Biometrics|No longer accepted in some contexts|

## Key points

- Biometrics/authenticators on phones are no longer sufficient for some higher maturity requirements.
- The issue is phishing resistance.
- Any code-matching method that can be given to someone else and used to gain access is considered **phishable**.
- Phishable MFA may be acceptable at **Level 1**, but not at **Level 2 or Level 3**.
- ASD is pushing **Windows Hello for Business**.
- Windows Hello for Business satisfies MFA requirements at all maturity levels.

## MFA maturity level notes

### Level 1

- MFA is required for online services.

### Level 2

- MFA is required for privileged and unprivileged users.
- Phishing-resistant MFA is required for online services.
- Successful and unsuccessful MFA events must be centrally logged.

---

# Restrict Administrative Privileges

## Level 1 notes

|Control|Notes|
|---|---|
|RA-01|Relevant to first-time onboarding, where a person’s identity is validated. Not about PIM by itself.|
|RA-02|Does not have to be PIM. A separate privileged account can satisfy the requirement.|
|RA-03|Applies to every account that does not need internet access for its purpose. Internet access must be physically or technically prevented, for example by policy, firewall, or application control.|
|RA-04|Example: an AWS admin account should only be able to access the AWS admin domain or required admin service.|
|RA-05|Separation must occur at a hardware or storage level, not just by logging out and logging back in. A privileged VM on an unprivileged host may count as separation.|
|RA-06|Reasonably standard control.|
|RA-07|Privileged accounts must not be able to log on directly to unprivileged workstations. Escalation may be acceptable, but direct login is not. LAPS can help manage this.|
|RA-08|Assurance requirement.|

## Level 2 notes

|Control|Notes|
|---|---|
|RA-01|Usually automated. User Access Reviews can count where needed.|
|RA-03 / RA-04|Virtualising privileged account environments inside an unprivileged environment is no longer sufficient. Access should be via a jump server.|
|RA-05|Confirm how LAPS supports this requirement.|

## Jump servers and SAWs

- A jump server can be virtual.
- It does not necessarily need to be physical.
- However, it must sit within the privileged environment.
- SAWs are essentially extra-hardened versions of jump boxes.

> **SAW:** Secure Administrative Workstation.

---

# Application Control

## General notes

- AppLocker is only suitable as a Windows-based solution for **Level 1**.
- WDAC is required for higher maturity levels.
- Airlock Digital was noted as a strong third-party solution.

## Level 1 focus

Level 1 focuses on high-risk user interaction points:

- User folders
- Temporary folders
- Web browsers
- Email clients

Reason: these are the highest-touch areas for users and common malware execution paths.

## AppLocker commands

Export effective AppLocker policy:

```powershell
Get-AppLockerPolicy -Effective -Xml > C:\Path\To\Output.xml
```

Generate Group Policy Results report for user-scope policy:

```powershell
gpresult /h C:\Path\To\Report.html /scope user
```

Use this for policies including Office macro settings.

## Important behaviour

- If AppLocker/WDAC is not in audit mode, and rules are not configured correctly, items may be blocked because there are no explicit allow rules.
- PowerShell scripts are not technically blocked in all cases.
- Instead, they may be forced to run in **Constrained Language Mode** rather than Full Language Mode.
- Many scripts will then fail because required functionality is unavailable.

---

# Office Macros

## Assessment tooling

- `e8MVT` is useful for Office macro assessment.

## Group Policy scope

- Office policy is mainly applied in **user context**.
- Check:

```text
Group Policy > User Scope
```

## Manual Trust Center checks

Office macro and trusted location settings can also be checked inside Office applications:

```text
File > Options > Trust Center > Trust Center Settings
```

Key issue:

- If users can change Trusted Locations, the configuration is not sufficient.
- Trusted Locations can bypass macro protections.

## Macro scope

Relevant applications include:

- Microsoft Office apps
- Other office suites that support VBS/VBA-style macros
- Any application that allows macro execution

## Mark of the Web

- Files can have a property showing they came from another computer or from the internet.
- This is visible at the bottom of the file properties window after right-clicking the file.
- The “Mark of the Web” flag is used to determine whether a file is treated as being from the internet.

## Useful Windows tools

|Tool|Purpose|
|---|---|
|`gpedit`|View where Group Policy settings are applied|
|`regedit`|Identify where Group Policy settings are applied for each app|
|RSoP|GUI version of `gpresult`|
|`gpresult`|Command-line Group Policy reporting|

---

# User Application Hardening

## Internet Explorer 11

- Internet Explorer 11 should be removed or disabled.
- It can still exist and be run natively if the correct PowerShell command is used.
- Otherwise, it usually redirects into Edge.
- It can also be disabled using application control.

Run Internet Explorer directly:

```powershell
Invoke-Item "C:\Program Files\Internet Explorer\iexplore.exe"
```

## Attack Surface Reduction rules

Microsoft Learn reference:

```text
learn.microsoft.com > Defender for Endpoint > Attack surface reduction rules overview
```

Use this to map ASD GUIDs to human-readable ASR rule names.

Show configured Attack Surface Reduction rule IDs:

```powershell
Get-MpPreference | Select-Object -ExpandProperty AttackSurfaceReductionRules_Ids
```

Generate computer-scope Group Policy report for ASR rules:

```powershell
gpresult /h C:\Users\Essential8\Desktop\priv_comp.html /scope computer
```

In the report, look under:

```text
Administrative Templates > Windows Components > Microsoft Defender
```

## Human-readable ASR script

Reference script:

```text
github.com/directorcia/Office365/blob/master/win10-asr-get.ps1
```

Note:

- Scripts need to be run from the `e8MVT` folder.

---

# Backups

## Key assessment point

- High availability is **not** a backup.

## Disaster Recovery and Business Continuity

For DR and BCP evidence:

- Testing frequency is determined by the frequency specified in the DR plan.
- If the DR plan says testing must occur frequently, the assessment will expect evidence that it occurred at that frequency.
- Reducing the required test frequency in the DR plan may help align the requirement with actual practice, but only if the reduced frequency is genuinely appropriate.

---

# Java

## Testing

- University of Houston Java test page was mentioned as a useful Java test page.

---

# Application hardening

## Installed applications

- The Essential Eight Assessment Process Guide contains a script to list all applications with uninstall functions.
- Use this to identify installed applications relevant to application hardening checks.

---

# Quick command reference

## AppLocker

```powershell
Get-AppLockerPolicy -Effective -Xml > C:\Users\Essential8\Desktop\ApplockerPolicy.xml
```

## Group Policy - user scope

```powershell
gpresult /h C:\Users\Essential8\UserReport.html /scope user
```

## Group Policy - computer scope

```powershell
gpresult /h C:\Users\Essential8\Desktop\priv_comp.html /scope computer
```

## Attack Surface Reduction IDs

```powershell
Get-MpPreference | Select-Object -ExpandProperty AttackSurfaceReductionRules_Ids
```

## Launch Internet Explorer 11 directly

```powershell
Invoke-Item "C:\Program Files\Internet Explorer\iexplore.exe"
```

### Script to print all uninstallable applications
```powershell
_function Analyze( $p, $f) {_  
    _Get-ItemProperty $p |foreach {_  
        _if (($_.DisplayName) -or ($_.version)) {_  
            _[PSCustomObject]@{_  
                _From = $f;_  
                _Name = $_.DisplayName;_  
                _Version = $_.DisplayVersion;_  
                _Install = $_.InstallDate_  
            _}_  
        _}_  
    _}_  
_}_  
_$s = @()_  
_$s += Analyze "HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*" 64_  
_$s += Analyze "HKLM:\Software\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*" 32_  
_$s | Sort-Object -Property Name_
```
---
