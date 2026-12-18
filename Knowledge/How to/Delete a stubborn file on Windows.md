# Delete a stubborn file on Windows

## 1. What actually worked: delete as SYSTEM with PsExec

On Windows 11, an `events.jsonl` file inside a GitHub Copilot session directory could not be deleted, even from an elevated Administrator terminal. **Launching Command Prompt as `NT AUTHORITY\SYSTEM` with PsExec and deleting the file there succeeded.** Scheduling deletion with MoveFile did not.

The successful procedure:

1. Get PsExec using **either** method:

   **WinGet:** install the PSTools package, which includes PsExec:

   ```powershell
   winget install --id Sysinternals.PsTools --exact
   ```

   After installation, close and reopen your terminal so it picks up any PATH changes.

   **Direct download:** download PsExec from Microsoft's Sysinternals live site using PowerShell:

   ```powershell
   Invoke-WebRequest -Uri "https://live.sysinternals.com/psexec.exe" -OutFile "$env:TEMP\psexec.exe"
   ```

2. Open **Command Prompt as Administrator**: search for `cmd`, right-click it, select **Run as administrator**, and accept the UAC prompt.
3. Launch a SYSTEM Command Prompt using the command matching your installation method.

   **With WinGet:**

   ```cmd
   psexec -i -s cmd.exe
   ```

   If `psexec` is not recognized in a newly opened terminal, use the full path to the installed `PsExec.exe`, or use the direct-download method below.

   **With the direct download:**

   ```cmd
   "%TEMP%\psexec.exe" -i -s cmd.exe
   ```

4. Accept the PsExec license agreement if prompted. In the new window, optionally confirm the account:

   ```cmd
   whoami
   ```

   It should report `nt authority\system`.

5. Delete the specific file:

   ```cmd
   del /f /q "C:\Users\flore\.copilot\session-state\a3380449-212a-46be-be71-0c4b28469d55\events.jsonl"
   ```

6. Confirm that it is gone:

   ```cmd
   dir /a "C:\Users\flore\.copilot\session-state\a3380449-212a-46be-be71-0c4b28469d55\events.jsonl"
   ```

   A **File Not Found** result, with no access error, confirms removal. Close the SYSTEM window when finished.

**Why this can help:** SYSTEM is a Windows service account with a different security context and extensive privileges. It can access some files that an elevated Administrator cannot. However, it does **not** universally override explicit ACL denials or active file locks. The success here establishes a working solution, not the precise original cause.

**Caution:** a SYSTEM terminal is highly privileged. Check the exact target and save any needed data before deleting. Do not use it for routine work or broaden the deletion to the whole `.copilot` or `session-state` directory.

## 2. Identify and release a process lock

For a new case, start with these less invasive diagnostics rather than immediately using SYSTEM. Administrator rights do not override a process handle opened without permission to share deletion.

### PowerToys File Locksmith

Microsoft PowerToys includes a utility for identifying processes using a file.

```powershell
winget install Microsoft.PowerToys
```

PowerToys is also available from the Microsoft Store.

1. Right-click the file in File Explorer.
2. Choose **What's using this file?** or the File Locksmith entry under **Show more options**, depending on the version.
3. Inspect the processes and their process IDs (PIDs). Use File Locksmith's administrator restart option if necessary to inspect processes running under other accounts.
4. Close the owning application normally, then retry deletion. If necessary, use **End Process**, knowing that unsaved work may be lost.

**In this case:** PowerToys was already installed, but File Locksmith returned **No results**. This does not prove that no lock exists: visibility, privileges, and timing can affect results.

### Sysinternals Process Explorer

A portable Microsoft tool with a more detailed view of process handles:

1. Download Process Explorer and run its executable, such as `procexp.exe`, as Administrator.
2. Press **Ctrl + F**, or select **Find → Find Handle or DLL...**.
3. Search for the filename, such as `events.jsonl`, or a distinctive part of its path.
4. Select a matching result to locate the process and handle.
5. Prefer closing the application normally. Terminating the identified process is an escalation; **Close Handle** is a last resort because forcibly closing a handle can destabilize the application or corrupt its data.

**In this case:** Process Explorer found no matching open handles. This did not establish that the file had a kernel-level lock or rule out every possible process interaction.

### Built-in Resource Monitor

No additional installation is required:

1. Press **Win + R**, enter `resmon`, and press **Enter**.
2. Open the **CPU** tab and expand **Associated Handles**.
3. Search for the filename.
4. Identify the owning process, close it normally if possible, and retry deletion. Use **End Process** only if needed.

Resource Monitor is another view of open handles, not a guaranteed way to find lower-level locks that other tools miss.

### Close the relevant application or stop a confirmed process

A file under `.copilot\session-state` may be in use by GitHub Copilot CLI, VS Code, or a related process. Its location alone does not prove which process is responsible.

Close relevant application windows and sessions first. If a diagnostic tool identifies a specific blocking PID, terminate only that process:

```powershell
Stop-Process -Id 12345 -Force
```

Replace `12345` with the actual confirmed PID. Avoid indiscriminately terminating all `code`, `node`, or Copilot processes: unrelated applications may use them. Suppressing errors or receiving no output is not proof that all relevant processes have stopped.

### LockHunter

A dedicated third-party alternative, useful when a locking process persists or restarts:

1. Install LockHunter.
2. Right-click the file and select **What is locking this file?**
3. Inspect the reported process before using its unlock/delete actions or **Delete at Next System Restart**.

The same cautions about forced termination and unsaved data apply.

## 3. Check attributes, ownership, and permissions

Use these approaches when the error suggests an access problem rather than a confirmed active lock. In the examples below, replace `C:\Path\To\Your\File.ext` with the exact target.

### Use the correct deletion syntax for the shell

In **PowerShell**:

```powershell
Remove-Item -LiteralPath "C:\Path\To\Your\File.ext" -Force
```

In **Command Prompt**:

```cmd
del /f /q "C:\Path\To\Your\File.ext"
```

**Important:** `del` is an alias for `Remove-Item` in PowerShell, so CMD switches such as `/f /q` do not work there. Open Command Prompt or enter `cmd` first if using CMD examples. `-LiteralPath` treats characters such as square brackets literally.

`-Force` can help with attributes such as hidden or read-only; it does not bypass NTFS permissions or an active sharing lock.

### Clear read-only, system, and hidden attributes

In **Command Prompt as Administrator**:

```cmd
attrib -r -s -h "C:\Path\To\Your\File.ext"
del /f /q "C:\Path\To\Your\File.ext"
```

These attributes are separate from ownership and ACL permissions. Read-only status alone does not explain every `takeown` failure.

**In this case:** `attrib` also returned **Access denied**.

### Take ownership and grant full control

In **Command Prompt as Administrator**:

```cmd
takeown /f "C:\Path\To\Your\File.ext"
icacls "C:\Path\To\Your\File.ext" /grant *S-1-5-32-544:F
del /f /q "C:\Path\To\Your\File.ext"
```

- `takeown` assigns ownership to the current user; adding `/a` assigns it to the local Administrators group instead.
- Ownership and permission to delete are distinct. Taking ownership can allow permissions to be changed, but does not itself guarantee deletion.
- `icacls` is the correct spelling, not `isacls`.
- `F` grants full control. `*S-1-5-32-544` identifies the built-in Administrators group without depending on its localized name.
- The named equivalent, `/grant Administrators:F`, can fail on a localized Windows installation with **No mapping between account names and security IDs was done**. The numeric SID avoids that name-resolution problem.
- Adding an Allow entry does not necessarily defeat an applicable explicit Deny entry.

**In this case:** the named Administrators grant failed, and `takeown` continued to fail on the file even after elevation. Ownership could be changed on its parent directory, but not on `events.jsonl`.

An **Access denied** result does not, by itself, prove that the terminal is unelevated, that an explicit Deny exists, that the ACL is corrupt, or that SYSTEM/TrustedInstaller owns the file. Confirm elevation through **Run as administrator** and the UAC prompt rather than relying solely on a terminal title.

### Last resort: repair or remove a disposable parent folder

Only consider this when **every item in the specific folder is disposable**. A recursive operation changes or deletes more than the problem file. Targeting the parent does not inherently bypass a child file's permissions or lock.

One permission-repair approach in **Command Prompt as Administrator** is:

```cmd
takeown /f "C:\Path\To\DisposableFolder" /r /d y
icacls "C:\Path\To\DisposableFolder" /grant *S-1-5-32-544:F /t
```

The `/d y` response is language-dependent. Review command output for individual files that still fail.

An alternative is to reset ACLs to inherited defaults from **PowerShell as Administrator**:

```powershell
icacls "C:\Path\To\DisposableFolder" /reset /t /c /l /q
```

This resets permissions rather than explicitly granting Administrators access. `/c` continues after errors; it does not mean that every item was repaired. Resetting ACLs may remove intentional custom permissions.

If the folder is confirmed disposable, remove that exact folder using **one** shell-appropriate command:

```powershell
Remove-Item -LiteralPath "C:\Path\To\DisposableFolder" -Recurse -Force
```

Or, in **Command Prompt**:

```cmd
rmdir /s /q "C:\Path\To\DisposableFolder"
```

The original troubleshooting targeted the single parent Copilot session folder, but the file remained inaccessible. Broad directory deletion was not the successful fix.

## 4. Delete during startup or in Safe Mode

### Schedule deletion with Sysinternals MoveFile

MoveFile can register a deletion for the next boot, when an ordinary application lock may no longer exist.

1. Download the executable in PowerShell:

   ```powershell
   Invoke-WebRequest -Uri "https://live.sysinternals.com/movefile.exe" -OutFile "$env:TEMP\movefile.exe"
   ```

2. Open **Command Prompt as Administrator** and pass an empty destination:

   ```cmd
   "%TEMP%\movefile.exe" "C:\Path\To\Your\File.ext" ""
   ```

3. Check the tool's output, restart Windows, and check whether the file remains.

The pending operation uses the Windows `PendingFileRenameOperations` mechanism. It is processed early in startup, not necessarily before every driver loads, and deletion is not guaranteed.

**In this case:** MoveFile did **not** remove the file.

### Use Safe Mode

Safe Mode starts Windows with a limited set of drivers and services, reducing interference from applications, extensions, and background services. It does not remove all drivers or bypass ACLs.

1. Save work and ensure you have the credentials needed to sign in; have your BitLocker recovery key available if device encryption is enabled.
2. Press **Win + R**, enter `msconfig`, and press **Enter**.
3. On the **Boot** tab, select **Safe boot → Minimal**, apply, and restart.
4. In Safe Mode, open **Command Prompt as Administrator** and delete the specific file:

   ```cmd
   del /f /q "C:\Path\To\Your\File.ext"
   ```

5. Open `msconfig` again, **uncheck Safe boot**, and restart normally. Otherwise, Windows will keep booting into Safe Mode.

Removing a confirmed disposable parent folder with `rmdir /s /q` is also possible, but has the same recursive-deletion risks described above.

For a one-time Safe Mode boot, Windows Recovery's **Troubleshoot → Advanced options → Startup Settings → Restart** avoids leaving a persistent `msconfig` setting.

## 5. Try WSL as an alternative interface

If Windows Subsystem for Linux is already installed, launch it from Terminal:

```powershell
wsl
```

Then, **inside the Linux shell**, use its mounted-drive path:

```bash
rm -f "/mnt/c/Users/flore/.copilot/session-state/a3380449-212a-46be-be71-0c4b28469d55/events.jsonl"
ls "/mnt/c/Users/flore/.copilot/session-state/a3380449-212a-46be-be71-0c4b28469d55/events.jsonl"
```

**Limitation:** WSL access to a Windows drive does not bypass Windows ACLs or all Windows file locks. This is an alternative interface, not a reliable privilege workaround. `rm -f` also succeeds silently when the file is already absent; check the exact target and distinguish **No such file or directory** from a permission error.

## Troubleshooting record and practical lessons

| Observation in this case | What it establishes |
|---|---|
| File Locksmith returned no results; Process Explorer found no matching handles. | Those searches did not identify a blocking process. |
| PowerShell rejected CMD-style `del /f /q`; `isacls` was mistyped. | Shell syntax and spelling errors obscured troubleshooting. |
| The named Administrators group could not be resolved. | A language-independent group SID was needed for that grant. |
| Parent-directory ownership could be changed, but the file still denied access; `attrib` also failed. | The file remained inaccessible through those operations, even after elevation. |
| MoveFile did not delete it. | Scheduling deletion at boot was insufficient in this case. |
| `del` from a PsExec SYSTEM prompt succeeded. | The successful method was deletion in the SYSTEM security context. |

An active Copilot/VS Code process, restrictive permissions, or interference from a service or filesystem filter were suggested explanations. Search indexing, Defender, and OneDrive were possible suspects, **not identified culprits**. No final diagnosis was established, and the successful SYSTEM deletion should not be treated as proof of a particular lock or ACL defect.

### Tool installation notes from the attempts

Direct Sysinternals downloads were used in the final instructions. Earlier suggestions included `winget install Microsoft.Sysinternals.PsExec` and `winget install Microsoft.Sysinternals.MoveFile`; these are not established working installation commands here. The PsExec installation attempt failed, and `Sysinternals.PSTools` was subsequently suggested as the package containing PsExec. Downloading PsExec directly avoided that package-name issue.

### Verify the result, not just the absence of command output

In PowerShell:

```powershell
Test-Path -LiteralPath "C:\Path\To\Your\File.ext"
```

`False`, with no accompanying access error, indicates that the target is absent. In CMD, use `dir /a` for the exact path so hidden files are included. If the file reappears, an application may be recreating it rather than the deletion having failed.

## Learn more

- [Microsoft Sysinternals: PsExec](https://learn.microsoft.com/en-us/sysinternals/downloads/psexec) — running processes in another security context.
- [Microsoft PowerToys: File Locksmith](https://learn.microsoft.com/en-us/windows/powertoys/file-locksmith) — finding processes that use a file.
- [Microsoft Sysinternals: Process Explorer](https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer) — inspecting processes, handles, and loaded DLLs.
- [Microsoft Sysinternals: PendMoves and MoveFile](https://learn.microsoft.com/en-us/sysinternals/downloads/pendmoves) — inspecting and scheduling file operations at boot.
- [LockHunter](https://lockhunter.com/) — a third-party tool for investigating and deleting locked files.

## Glossary

| Français | English | 日本語 |
|---|---|---|
| Fichier verrouillé | Locked file | ロックされたファイル |
| Descripteur de fichier (handle) | File handle | ファイルハンドル |
| Identifiant de processus (PID) | Process ID (PID) | プロセス ID（PID） |
| Liste de contrôle d'accès (ACL) | Access control list (ACL) | アクセス制御リスト（ACL） |
| Propriétaire du fichier | File owner | ファイルの所有者 |
| Identificateur de sécurité (SID) | Security identifier (SID) | セキュリティ識別子（SID） |
| Élévation de privilèges | Privilege elevation | 権限の昇格 |
| Contrôle de compte d'utilisateur (UAC) | User Account Control (UAC) | ユーザーアカウント制御（UAC） |
| Compte SYSTEM | SYSTEM account | SYSTEM アカウント |
| Attribut lecture seule | Read-only attribute | 読み取り専用属性 |
| Mode sans échec | Safe Mode | セーフモード |
| Pilote de système de fichiers | Filesystem driver | ファイルシステムドライバー |
| Suppression au prochain démarrage | Deletion at next boot | 次回起動時の削除 |
| Sous-système Windows pour Linux (WSL) | Windows Subsystem for Linux (WSL) | Windows Subsystem for Linux（WSL） |
