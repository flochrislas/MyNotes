
Antivirus BitDefender was giving me warning every times I started Windows:
```txt
Feature: Advanced Threat Defense

Application wscript.exe has been detected as potentially malicious and was blocked. Application path: C:\Windows\System32\wscript.exe Command line parameters: "C:\Windows\System32\wscript.exe" "C:\Users\flore\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\Taskmgr.vbs" Detection ID: SuspiciousBehavior.FCAD2CB97E35D56C
```

Reading [Quora](https://qr.ae/pAodKF)
>If the copy of that file on your machine is genuine (i.e. the one provided by Microsoft) then no, it isn't malware - it’s the GUI version of the Windows Scripting Host.
Unfortunately since that file isn’t digitally signed by Microsoft (even on Windows 10) it’s not entirely straightforward to validate it.
If you’re asking about that file because your antivirus has flagged it up, then it may be corrupted / infected or the AV could simply be reporting it incorrectly (false positive). Don’t forget that as wscripte.exe is a system file, you could try using system file checker (SFC /scannow) to make sure it’s valid and undamaged.


I followed:
Use the System File Checker tool to repair missing or corrupted system files ([Microsoft](https://support.microsoft.com/en-us/topic/use-the-system-file-checker-tool-to-repair-missing-or-corrupted-system-files-79aa86cb-ca52-166a-92a3-966e85d4094e))
In cmd as administrator:
```cmd
DISM.exe /Online /Cleanup-image /Restorehealth

sfc /scannow
```

Resulting in:
```txt
C:\Windows\System32>DISM.exe /Online /Cleanup-image /Restorehealth

Deployment Image Servicing and Management tool
Version: 10.0.26100.1150

Image Version: 10.0.26100.3775

[==========================100.0%==========================] The restore operation completed successfully.
The operation completed successfully.

C:\Windows\System32>sfc /scannow

Beginning system scan.  This process will take some time.

Beginning verification phase of system scan.
Verification 100% complete.

Windows Resource Protection found corrupt files and successfully repaired them.
For online repairs, details are included in the CBS log file located at
windir\Logs\CBS\CBS.log. For example C:\Windows\Logs\CBS\CBS.log. For offline
repairs, details are included in the log file provided by the /OFFLOGFILE flag.
```

Logs
```log
2025-04-28 11:15:25, Info                  CSI    000002c5 [SR] Beginning Verify and Repair transaction
2025-04-28 11:15:25, Info                  CSI    000002c6 Hashes for file member [l:12]'mscormmc.dll' do not match.
 Expected: {l:32 ml:33 b:65af4e76bde404886b038024fbddd534d5e50205e7065483072d8dd2a6490aad}.
 Actual: {l:32 b:cc8bc6700d3f44928b8c7022569beda57ab7971326be21f131498e9456f4c8a4}.
2025-04-28 11:15:25, Info                  CSI    000002c7 [SR] Repairing file \??\C:\WINDOWS\Microsoft.NET\Framework\v1.0.3705\\mscormmc.dll from store
2025-04-28 11:15:25, Info                  CSI    000002c8 [SR] Verify complete

...


2025-04-28 11:15:27, Info                  CSI    000002d7 [SR] Verify complete
2025-04-28 11:15:27, Info                  CSI    000002d8 [SR] Repairing 1 components
2025-04-28 11:15:27, Info                  CSI    000002d9 [SR] Beginning Verify and Repair transaction
2025-04-28 11:15:27, Info                  CSI    000002da Hashes for file member [l:12]'mscormmc.dll' do not match.
 Expected: {l:32 ml:33 b:65af4e76bde404886b038024fbddd534d5e50205e7065483072d8dd2a6490aad}.
 Actual: {l:32 b:cc8bc6700d3f44928b8c7022569beda57ab7971326be21f131498e9456f4c8a4}.
2025-04-28 11:15:27, Info                  CSI    000002db [SR] Repairing file \??\C:\WINDOWS\Microsoft.NET\Framework\v1.0.3705\\mscormmc.dll from store
2025-04-28 11:15:27, Info                  CSI    000002dc [SR] Repair complete
2025-04-28 11:15:27, Info                  CSI    000002dd [SR] Committing transaction
```
# Search for more
- Togoda: https://togoda.com/search?query=Windows%20system%20files%20integrity%20check
- Google: https://www.google.com/search?q=Windows+system+files+integrity+check
- Google FR: https://www.google.fr/search?q=Windows+system+files+integrity+check
- Yahoo Japan: https://search.yahoo.co.jp/search?p=Windows+system+files+integrity+check
- Brave: https://search.brave.com/search?q=Windows+system+files+integrity+check
- DuckDuckGo: https://duckduckgo.com/?q=Windows+system+files+integrity+check
- Yandex: https://yandex.com/search/?text=Windows+system+files+integrity+check
- Bing: https://www.bing.com/search?q=Windows+system+files+integrity+check

- Reddit: https://www.reddit.com/search/?q=Windows+system+files+integrity+check
- Quora: https://www.quora.com/search?q=Windows%20system%20files%20integrity%20check
- Wikipedia: https://www.wikipedia.org/wiki/Windows+system+files+integrity+check
- Internet Archive: https://archive.org/search?query=Windows+system+files+integrity+check
- Anna's Archive: https://annas-archive.se/search?q=Windows+system+files+integrity+check

[Ask AIs](https://tenbin.ai/workspace)
[Ask Perplexity](https://www.perplexity.ai/)
[Ask ChatGPT Search](https://chatgpt.com/?hints=search)
[Ask French SearXNG](https://searx.ox2.fr/search)  ([other SearXNG instances](https://searx.space/))

***
Nodes: 
***
Tags: 
