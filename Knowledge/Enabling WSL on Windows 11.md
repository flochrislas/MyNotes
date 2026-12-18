---
aliases:
  - Enabling WSL on Windows 11
---
To install WSL on Windows 11, you can run this command in an elevated PowerShell (Run as Administrator):

  wsl --install

  This will:
  - Enable the WSL feature
  - Install the latest WSL kernel
  - Install Ubuntu as the default Linux distribution

  After installation, you'll need to restart your computer. Would you like me to guide you through the installation?

> would this make my computer any slower when I play video games or do other work ?

● No, WSL will not slow down your computer when gaming or doing other work.

  Here's why:

  How WSL Works

  - WSL only uses system resources when you actively run it
  - When you're not using WSL, it sits idle and consumes virtually nothing
  - It's not a full virtual machine running in the background

  Resource Usage

  - At rest: Near zero CPU/RAM impact
  - When running: Uses resources only for what you're doing inside it
  - Storage: Takes ~1-2 GB of disk space for a basic Ubuntu install

  Gaming Impact

  - No performance hit while gaming (WSL isn't running during games)
  - No additional overhead on your GPU
  - No background processes competing for resources

  The Only Considerations

  - Disk space: You'll need a few GB for the Linux distribution
  - Hyper-V: WSL2 uses Hyper-V virtualization, which is already enabled on most Windows 11 systems. In rare cases, some older anti-cheat systems had issues with Hyper-V, but this is
  largely resolved now.

  You can also manually shut down WSL anytime with wsl --shutdown if you want to be certain it's not running.


# Enabling virtualization in the BIOS

Found the issue. Hardware virtualization is disabled in your BIOS:

  HyperVisorPresent: False
  HyperVRequirementVirtualizationFirmwareEnabled: False

  You need to enable virtualization in BIOS

  Steps:

  1. Restart your computer
  2. Enter BIOS/UEFI setup - Press the key during boot (usually F2, F10, F12, DEL, or ESC depending on your motherboard/laptop brand)
  3. Find the virtualization setting - Look for one of these names:
    - Intel CPU: "Intel VT-x", "Intel Virtualization Technology", or "VT-x"
    - AMD CPU: "AMD-V" or "SVM Mode"

  Usually found under: Advanced → CPU Configuration or Security → Virtualization
  4. Enable it and Save & Exit (usually F10)
  5. After Windows boots, run in elevated PowerShell:
  wsl --install

  What's your PC?

  If you tell me your laptop brand/model or motherboard, I can give you more specific BIOS navigation instructions.

> ASUS TUF GAMING X570-PLUS

● Great, that's an AMD Ryzen board. Here are the exact steps for your ASUS TUF GAMING X570-PLUS:

  Enable SVM Mode (AMD Virtualization)

  1. Restart your PC
  2. Press DEL or F2 repeatedly during boot to enter BIOS
  3. Press F7 to switch to Advanced Mode (if you're in EZ Mode)
  4. Navigate to:
  Advanced → CPU Configuration → SVM Mode
  5. Set SVM Mode to Enabled
  6. Press F10 to Save & Exit, confirm with OK
  7. After Windows boots, open PowerShell as Administrator and run:
  wsl --install

  Quick Visual Path

  [DEL at boot] → [F7 Advanced Mode] → Advanced tab → CPU Configuration → SVM Mode → Enabled → [F10 Save & Exit]

  That's it. The setting is straightforward on ASUS boards. Let me know once you've done this and rebooted.

> Is there any drawback in enabling this ? Why is it not enabled by default ?

● Good question. Here's the honest breakdown:

  Why It's Disabled by Default

  - Historical reasons: Virtualization was originally a server/developer feature, not mainstream
  - Conservative defaults: Motherboard manufacturers disable features you "might not need"
  - Security philosophy: Fewer enabled features = smaller attack surface (in theory)

  Potential Drawbacks

  Mostly theoretical:

  - Hypervisor-based malware: Rare rootkits can abuse virtualization to hide deeper in the system. This is an advanced threat most users will never encounter.
  - Some old anti-cheat software: A few years ago, games like Valorant's Vanguard had conflicts. This is largely resolved now.

  Practical:

  - None, really. No performance penalty. No compatibility issues with modern software.

  Why You Should Enable It

  Modern Windows 11 actually wants it on for security features:
  - Core Isolation / Memory Integrity (uses VBS)
  - Credential Guard
  - Windows Sandbox
  - WSL2, Docker, Android emulators

  Many of these are enabled by default on new Windows 11 PCs, meaning virtualization is expected to be on.

  Bottom Line

  In 2026, enabling SVM/VT-x is the norm. The "risks" are outdated concerns. Microsoft and game developers now assume it's enabled. You're more likely to run into problems with it off
  than on.


# Success
![[Pasted image 20260126214549.png]]

# Search for more
- Togoda: https://togoda.com/search?query=Enabling%20WSL%20on%20Windows%2011
- Google: https://www.google.com/search?q=Enabling+WSL+on+Windows+11
- Google FR: https://www.google.fr/search?q=Enabling+WSL+on+Windows+11
- Yahoo Japan: https://search.yahoo.co.jp/search?p=Enabling+WSL+on+Windows+11
- Brave: https://search.brave.com/search?q=Enabling+WSL+on+Windows+11
- DuckDuckGo: https://duckduckgo.com/?q=Enabling+WSL+on+Windows+11
- Yandex: https://yandex.com/search/?text=Enabling+WSL+on+Windows+11
- Bing: https://www.bing.com/search?q=Enabling+WSL+on+Windows+11

- Reddit: https://www.reddit.com/search/?q=Enabling+WSL+on+Windows+11
- Quora: https://www.quora.com/search?q=Enabling%20WSL%20on%20Windows%2011
- Wikipedia: https://www.wikipedia.org/wiki/Enabling+WSL+on+Windows+11
- Internet Archive: https://archive.org/search?query=Enabling+WSL+on+Windows+11
- Anna's Archive: https://annas-archive.se/search?q=Enabling+WSL+on+Windows+11

[Ask AIs](https://tenbin.ai/workspace)
[Ask Perplexity](https://www.perplexity.ai/)
[Ask ChatGPT Search](https://chatgpt.com/?hints=search)
[Ask French SearXNG](https://searx.ox2.fr/search)  ([other SearXNG instances](https://searx.space/))

***
Nodes: 
***
Tags: 
