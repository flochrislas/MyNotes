
See [[Hacking - PS4 Playstation 4 pirate]] and [[PS4 and Playstation exclusive games]]

# PS4 homebrew: choosing a console, preserving firmware, and upgrading storage

**Main conclusion:** homebrew compatibility depends primarily on the **exact system-software version**, not on whether the console is an original PS4, Slim, or Pro. A verified **PS4 Pro CUH-7000B B01 on firmware 9.00** is a strong candidate. A Pro on **10.50** is also usable, but the available entry points and initial setup differ.

**Documentation review: 21 September 2026.** Compatibility changes over time. The project documentation linked below supports the specific 9.00 and 10.50 recommendations; it does not establish a definitive, platform-wide jailbreak ceiling for every newer firmware. An exploitable vulnerability, a working exploit implementation, and a compatible homebrew enabler are three different things.

## 1. Firmware, hardware revision, and buying priorities

### What to check first

Read the version directly on the console:

**Settings → System → System Information → System Software**

Do this **before buying, updating, initializing, or replacing the internal drive**. Ask the seller to demonstrate the version on the actual console rather than relying solely on the listing.

For a homebrew purchase, prioritize:

1. **Verified firmware and a documented working method** for that exact version.
2. **Hardware condition:** reliable booting, cooling and fan noise, drive health, HDMI output, USB ports, Ethernet, controller connection, and optical drive if the chosen method needs it.
3. **CUH revision, price, and storage**, once firmware compatibility is established.

Avoid connecting an unconfigured console to the internet or accepting an update prompt. Disable automatic system-software downloads and consider blocking internet access at the router while retaining local networking. DNS-based update blocking and GoldHEN's update-blocking feature can help, but neither should be treated as an unconditional guarantee.

### What the CUH number tells you

The **CUH identifier** describes the hardware family and regional/revision variant. It is not the firmware version.

| PS4 Pro family | Practical significance |
|---|---|
| CUH-7000 / CUH-70xx | Original Pro revision; still a valid homebrew platform on supported firmware. |
| CUH-7100 / CUH-71xx | Later hardware revision; evaluate condition and firmware rather than assuming better exploit compatibility. |
| CUH-7200 / CUH-72xx | Latest main Pro revision; generally noted for quieter operation and revised cooling/power arrangements, not a special homebrew advantage. |

The noise and condition of an individual used machine may matter more than its revision. A newer CUH on unsuitable firmware is not automatically preferable to an older CUH on 9.00. Conversely, firmware should not justify buying damaged hardware at an unreasonable premium.

The same firmware-first rule applies to **original PS4 and PS4 Slim** models. Some methods have additional hardware or application prerequisites, so CUH is useful information even though it is not the primary compatibility test.

### The specific console considered

| Item | Specification |
|---|---|
| Model | PlayStation 4 Pro |
| Full identifier | CUH-7000B B01 |
| Market | Japanese model |
| Colour | Jet Black |
| Listed internal storage | 1 TB |
| Confirmed system software | 9.00 |

The valuable feature for homebrew is **firmware 9.00**, not the CUH-7000B designation by itself. Another healthy PS4 model on 9.00 can provide similar exploit access.

There is no need to reject this console merely to find a CUH-7100 or CUH-7200. At comparable prices, a later revision on the same supported firmware may be attractive for noise and condition.

## 2. Resetting, reinstalling, and downgrading are different operations

| Operation | Effect on firmware and data |
|---|---|
| Factory reset / initialization | Erases user data and settings, depending on the option. Does **not** restore the firmware originally shipped with the console. |
| Reinstalling system software | Recreates the system installation, for example after replacing a drive. Requires an appropriate recovery/reinstallation package. |
| Updating | Installs a newer system version, potentially removing exploit compatibility. |
| Downgrading | Not normally possible by choosing an older official update file, resetting the console, or fitting a blank drive. |

The console retains security/version information outside the replaceable HDD. A new drive therefore does not make an arbitrary older firmware acceptable.

Specialist hardware-revert techniques exist under constrained conditions, but they are not a general-purpose downgrade service and should not inform a normal buying decision. **Buy a console already on the firmware you need.**

Resetting a 9.00 console does not inherently upgrade it, but it can remove the applications, saves, or configuration required by an existing exploit setup. Preserve those before initializing.

## 3. Userland access, kernel access, and GoldHEN

### Userland access

A **userland exploit** gains code execution in a particular application or process, such as a browser or PlayStation Vue. Its capabilities depend on the process's permissions and remaining sandbox restrictions.

Possible uses include:

- Running limited payloads or proof-of-concept code inside the compromised process.
- Studying vulnerabilities and testing research tools.
- Accessing functionality or data available to that process.
- Providing an entry point for a separate kernel exploit.

Userland access alone does **not** imply unrestricted system access, kernel-memory modification, installation and execution of arbitrary unsigned PS4 applications, or compatibility with the normal GoldHEN ecosystem.

### Kernel access and the homebrew enabler

A **kernel exploit** gives deeper operating-system control. In a typical browser/application chain:

`Userland entry point → kernel exploit → compatible HEN payload → homebrew`

Not every method follows this exact sequence: **PPPwn** reaches kernel code execution through a network vulnerability rather than first exploiting the browser.

**GoldHEN** is a homebrew-enabler payload, not the initial exploit and not a permanently installed replacement operating system. Its features include homebrew support, Debug Settings, package installation, FTP, payload loading, plugins, supported external storage, and Rest Mode support.

This can enable unsigned community applications, file managers and utilities, compatible emulators, system customization, and homebrew development. Performance and compatibility still depend on the individual application.

**Kernel access is not the same as persistence.** Even a full working jailbreak normally has to be reactivated after a cold boot.

## 4. Firmware landscape and release-date caveats

The following is a **selected timeline from the original discussion**, not a list of every PS4 release. Older firmware release dates must not be confused with the later dates on which exploits were published.

Dates marked **†** are retained from the draft but were not independently confirmed during consolidation. They are historical pointers, not verified release records or a basis for choosing firmware.

| Firmware | Release date or period | Homebrew interpretation |
|---|---|---|
| 1.50 | November 2013 public launch era | Historical research territory, not a recommendation for a modern GoldHEN setup. The draft's 26 October 2013 date should not be treated as the public launch date. |
| 1.76 | 2 September 2014 | Historical exploit milestone. The draft's 20 August date differs from the public release history consulted. |
| 4.05 | 2016 | Established historical jailbreak target. |
| 5.05 | 2018 | Established jailbreak target; explicitly listed by GoldHEN. |
| 6.72 | 2019 | Established jailbreak target; explicitly listed by GoldHEN. The draft's 2020 release year was incorrect. |
| 7.02 | 2019 | Exploit options exist. The draft's 2020 release year was incorrect. |
| 7.55 | 2020 | Exploit options exist; select a compatible implementation and HEN. |
| 8.00–8.52 | 2020–2021 | Within the tested PSFree/Lapse range; exact payload support still matters. |
| **9.00** | **15 September 2021** | Well-established target with several routes, including pOOBs4, PSFree/Lapse, Vue/Lapse, and PPPwn. GoldHEN support is explicit. |
| 9.03–9.60 | 2021–2022 | Modern exploit options exist; pOOBs4's published 9.00 implementation is not the method for this range. |
| 10.00–10.71 | 2022–2023 | Vue/Lapse and supported PPPwn implementations are relevant; the reviewed PSFree/Lapse repository does not support this range. |
| **10.50** | **March 2023** | Supported by PPPwn and explicitly by GoldHEN; Vue/Lapse is another route. |
| 11.00 | 13 September 2023 † | Supported by PPPwn and explicitly by GoldHEN. |
| 11.02 | 6 December 2023 † | Within Vue/Lapse's documented range; outside PPPwn's published support. |
| 11.50 | 13 March 2024 † | Within Vue/Lapse's documented range; verify the HEN separately. |
| 11.52 | 17 July 2024 † | Within Vue/Lapse's documented range; verify the HEN separately. |
| 12.00 | 12 September 2024 † | Within Vue/Lapse's documented range. |
| 12.02 | 30 January 2025 † | Upper limit stated for Lapse in the reviewed projects. |
| 12.50 | 25 March 2025 † | Vue After Free documents a chain using Netctrl/Poopsploit rather than Lapse. |
| 12.52 | 9 July 2025 † | Same distinction: verify both the exploit implementation and HEN support. |
| 13.00 | 17 September 2025 † | Vue After Free documents a functional chain using Netctrl/Poopsploit. This alone does not establish GoldHEN support. |
| 13.02 | 1 October 2025 † | Vue After Free documents userland execution, not a full jailbreak using that repository. |
| 13.04 | 28 January 2026 † | Same repository-specific userland-only limitation. |
| 13.50 | 17 March 2026 † | Outside the full-jailbreak range documented by the primary projects reviewed here. Recheck current project releases. |
| 13.52 | June 2026; draft gives 16 June † | Current full-jailbreak status was not reliably established here. Secondary reports conflict; do not extrapolate from older charts. |
| 14.00 | Draft gives 16 September 2026 † | Release details and exploit status were not independently confirmed here. Do not assume compatibility. |

**Do not simplify this into “every firmware from 5.05 to 13.00 supports the same jailbreak.”** A vulnerability's scope can be broader than a project's implemented support, and HEN compatibility can be narrower still.

For example, the reviewed GoldHEN release notes explicitly list **5.05, 6.71/6.72, 9.00, 9.60, 10.00/10.01, 10.50, 10.70/10.71, and 11.00**. They do not substantiate a blanket claim of GoldHEN support through 13.00.

For buying purposes, **9.00 and 10.50 are documented choices**. Preserve either rather than updating simply because a newer version is said to be exploitable.

## 5. Exploit methods versus host websites

A **host** serves exploit code, payload selections, and a user interface. It may offer caching or an offline distribution. A host's branding is not the exploit itself.

### Main methods

| Method | Firmware relevance | Recurring requirements | Main trade-off |
|---|---|---|---|
| **PSFree + Lapse** | Reviewed repository has a tested PS4 chain for **7.00–9.60**, including 9.00; not 10.50. | Browser and access to the exploit files, through a suitable host, supported cache, or local server. No pOOBs4 exploit USB. | Convenient on 9.00; offline behavior and payload delivery depend on the distribution. |
| **Vue After Free + Lapse** | Reviewed project documents Lapse use on **7.00–12.02**, including 9.00 and 10.50. | Prepared Vue application/save setup and a **network connection**, even if it has no internet access. | Feature-rich, with payload and automation options; initial installation and recovery require care. |
| **Vue After Free + Netctrl/Poopsploit** | Project defaults to this kernel exploit on **12.50–13.00** and offers it on some lower versions. | Vue prerequisites and a compatible HEN. | Extends that project's full chain beyond Lapse's ceiling; does not make newer firmware universally supported. |
| **pOOBs4** | Published implementation targets **9.00**. | Browser entry point and a specially prepared USB device inserted when prompted. | Established fallback; the physical USB step is less convenient unless automated. |
| **PPPwn** | Published support includes **9.00, 10.50, and 11.00**, among other explicitly listed releases. | Ethernet and an external device running the exploit, plus a compatible HEN-loading stage. | Useful for automation, but needs extra hardware/configuration. The original proof of concept alone is not a complete GoldHEN installer. |
| **BD-JB / disc-based HEN loaders** | Compatibility depends on the exact project, disc image, kernel chain, and firmware. | Working Blu-ray drive, prepared disc, and any required prior disc-playback activation. | Alternative physical entry point; do not infer support merely from the label “BD-JB.” |

The PSFree repository distinguishes **vulnerability scope** from its **tested implementation**: its PS4 PSFree scope is 6.00–9.60 and Lapse scope is 1.01–12.02, but its currently documented tested chain is only 7.00–9.60.

Vue After Free similarly distinguishes userland execution on **5.05–13.04** from its documented complete chains. Its userland support on 13.02/13.04 does not mean that repository provides a full jailbreak there.

### Hosts mentioned in the discussion

**GamerHack, Karo, WebKitty, and PSX8** were mentioned as possible interfaces or distributions. They should be evaluated individually rather than assigned a universal “best in 2026” ranking.

Before choosing one, check:

- **Exact firmware and chain:** a firmware selector is not proof that every listed configuration works.
- **Payload version:** identify the bundled GoldHEN/HEN version and its firmware support.
- **Maintenance and provenance:** prefer identifiable maintainers, source repositories, and documented releases over copied sites or advertisements.
- **Offline support:** distinguish a fully cached browser host, a local server, and an application that still needs a local network.
- **DNS requirements:** DNS configuration is not inherently required by every host, and a DNS service is not the kernel exploit.
- **Reliability:** anecdotal reports are useful, but success rate depends on implementation, payload, browser state, and console. No controlled comparison was established in the original discussion.

For a 9.00 console, a reasonable arrangement is **PSFree/Lapse as a convenient browser route, with pOOBs4 as a fallback**. Vue is another option after its prerequisites are understood. A locally served or cached setup can reduce dependence on a public website, but caching does not make the jailbreak persistent.

## 6. Choosing between firmware 9.00 and 10.50

| Question | 9.00 | 10.50 |
|---|---|---|
| Documented kernel exploit options? | Yes. | Yes. |
| Explicit GoldHEN support? | Yes. | Yes; added in the reviewed v2.4b18 release notes. |
| Reviewed PSFree/Lapse browser chain? | Supported. | Not supported. |
| Vue/Lapse? | Supported, with setup prerequisites. | Supported, with setup prerequisites. |
| Traditional pOOBs4 USB method? | Supported. | Not the published target. |
| PPPwn? | Listed by the project. | Listed by the project. |
| Homebrew package installation after loading GoldHEN? | Available. | Available. |
| Persistent after full power-off? | No, for the methods described here. | No, for the methods described here. |

At similar prices and condition, **9.00 is an attractive starting point** because of its mature ecosystem and multiple convenient routes. A cheaper or better-condition **10.50 Pro remains a reasonable purchase**; it is not disqualified from homebrew or package installation.

“FW9” and “FW10” are too imprecise for setup instructions. **9.00 is not interchangeable with 9.03, and 10.00 is not interchangeable with 10.50.**

## 7. From a stock console to installing homebrew packages

The broad workflow is the same on 9.00 and 10.50; the exploit and initial preparation differ.

1. **Record and preserve the firmware.** Verify the exact version and configure update precautions before permitting internet access.
2. **Back up existing data.** A factory reset is not inherently necessary. Some Vue setup routes restore a system backup and **erase existing console data**; its external-storage imaging route also erases the target external drive.
3. **Choose a documented route for the exact firmware.** For 9.00, PSFree/Lapse or pOOBs4 are established choices. For 10.50, examine Vue/Lapse prerequisites or a compatible PPPwn setup.
4. **Trigger the exploit and load a supported GoldHEN build.** Check that the expected GoldHEN menu or Debug Settings are available. An exploit success message alone does not prove that the HEN loaded.
5. **Prepare a legitimate homebrew `.pkg`.** A normal exFAT USB drive is convenient for large files. FAT32 has a per-file limit just under 4 GiB. This transfer drive is conceptually separate from a specially imaged pOOBs4 exploit drive.
6. **Open Package Installer.** Depending on the GoldHEN version, it is exposed through GoldHEN's Debug Settings or the system Debug Settings under Game. Select the package and install it.
7. **Launch the installed application from the home screen.** For compatible software with separate components, the usual order is **base application/game → update → DLC**.

The `.pkg` extension is a **container format**, not proof of piracy or permission to use its contents. Homebrew, official applications, updates, DLC, and legally created backups can all use packages. An official retail package may still require its licence; the presence of Package Installer does not make every package runnable. Ownership alone does not settle all copying or circumvention rules, which vary by jurisdiction.

Further compatibility checks include the title/content identifier, base-game and update relationship, minimum firmware, and payload requirements. GoldHEN does not automatically make software targeting newer firmware compatible with an older system.

## 8. Replacing the internal HDD without losing firmware 9.00

### Drive specifications

The CUH-7000B's 1 TB internal drive can be replaced.

| Requirement | What to buy or check |
|---|---|
| Form factor | **2.5-inch** drive. |
| Interface | **SATA**, not a bare M.2/NVMe drive. The Pro has a SATA III interface. |
| Thickness | **9.5 mm or less**; common 7 mm SATA SSDs fit. |
| Technology | HDD or SATA SSD. |
| Straightforward upgrade | **2 TB SATA SSD** for a balance of capacity, responsiveness, and cost. |
| Larger option | **4 TB SATA SSD**, after checking the exact model and current compatibility reports. |

**2 TB is not a universal internal-drive ceiling.** Larger SATA SSDs are used in PS4 Pro systems, but physical fit alone does not establish every capacity's support. Many large 2.5-inch HDDs are 15 mm thick and will not fit the standard bay. For capacities beyond 4 TB, investigate the exact configuration, initialization, and Rest Mode behavior before buying; do not infer an unlimited capacity from SATA compatibility.

An SSD can improve loading times and responsiveness, but it does not normally create a substantial FPS increase. Game engines, CPU limits, and the console's storage stack still constrain the benefit.

An external USB drive is another way to expand application storage without replacing the internal system drive. **PS4 extended storage and a normal exFAT transfer drive are different formats and uses**; formatting a drive as extended storage erases it. External-storage capacity specifications should not be mistaken for an internal-drive guarantee.

### Prepare before opening the console

- Confirm that the machine really runs **9.00** and first verify that it works with its original drive.
- Back up saves and any applications, captures, or exploit setup data you need. Check the requirements for restoring them to the intended account.
- Obtain the **full 9.00 recovery/reinstallation file**, not merely the smaller incremental update package.
- Verify the firmware number, package type, and published checksum using reputable references. A checksum helps detect corruption or a mismatch, but a checksum copied from the same untrusted source does not establish authenticity.
- Prepare a USB drive and a suitable Phillips screwdriver. Keep the original internal drive intact until the replacement works.

**Do not blindly download Sony's current reinstallation file:** the support page normally supplies the current firmware, which would defeat the goal of preserving 9.00. If the correct recovery package is unavailable, postpone the upgrade.

### Physical replacement and reinstallation

1. Fully shut down the console, wait until its indicators are off, unplug all cables, and let it cool.
2. Place the CUH-7000-series console as shown in Sony's model-specific instructions and remove the HDD-bay cover.
3. Remove the retaining screw and slide out the drive bracket.
4. Remove the four bracket screws, replace the old drive with the new SATA drive, and refit the screws without overtightening.
5. Slide the bracket back in, secure it, and replace the cover.
6. Reconnect the console and use Safe Mode's **Initialize PS4 (Reinstall System Software)** option with the correct recovery USB. This initializes the replacement drive.
7. Follow the documented USB folder layout, typically `PS4\UPDATE\PS4UPDATE.PUP`, and confirm that the offered version is **9.00** before proceeding.
8. Confirm the installed firmware, restore the intended data, and re-establish the chosen homebrew setup.

The physical swap may take around **10–15 minutes**, but backup, reinstallation, and restoration can take substantially longer.

The replacement itself does not automatically update the console; **the recovery package you install is the critical choice**. Keeping the original drive is useful, but it is not a rollback method if the console's firmware is later updated.

## 9. Persistence, USB requirements, and daily use

### What survives a shutdown?

Separate **files stored on disk** from **the active in-memory jailbreak state**.

| Event | Expected result |
|---|---|
| Normal full shutdown | Installed applications and data remain; the active jailbreak is lost. |
| Reboot or cold boot | Re-run the exploit and load GoldHEN before using applications that require it. |
| Rest Mode and wake | The active state may survive if the exploit, payload, applications, and settings support it reliably. |
| Loss of power or unplugging | Treat the next start as a cold boot; the exploit must run again. Abrupt power loss also risks data corruption. |

A payload file may remain on disk, but that does **not** mean GoldHEN is active after reboot. Nor do all installation methods store or reload it in the same way.

Typical workflows:

```text
Initial setup:
Prepare exploit → jailbreak → load GoldHEN → install homebrew

After a full shutdown:
Power on → run exploit again → load GoldHEN → use installed homebrew

After a successful Rest Mode cycle:
Wake → confirm GoldHEN is still active → continue
```

### Is a USB stick required at every boot?

**Not necessarily.** The answer depends on the exploit and payload-loading arrangement.

- **pOOBs4:** ordinarily needs the special exploit USB step each time the exploit is run. Follow its timing instructions and remove that device before rebooting, as the project warns.
- **PSFree/Lapse:** does not need pOOBs4's special USB, though exploit files and a payload must still be available through the chosen setup.
- **Vue After Free:** its documented setup can store the payload on the internal drive after initial preparation. It still requires a network connection to launch, even when the internet is blocked.
- **PPPwn:** requires a connected Ethernet exploit device each time it runs. Some loaders copy the payload internally after first use, removing the recurring payload-USB requirement, not the recurring exploit requirement.

A USB used to transfer `.pkg` files is a separate matter: it need not stay attached after installation unless the application itself depends on external storage.

### Can the jailbreak be truly permanent?

**None of the methods described here provides persistent custom firmware that remains active through a complete power cycle.** Automatic re-exploitation is not the same as a jailbreak surviving reboot.

| Approach | What actually happens |
|---|---|
| Persistent CFW, in the strict sense | Modified firmware or a boot chain remains effective after power-off; not provided by the setups described here. |
| Automated exploit | A helper device or application re-runs the exploit and reloads the HEN after boot. |
| Rest Mode | Preserves the existing running state when suspend/resume succeeds and power is maintained. |

An Ethernet-capable Raspberry Pi or similar helper can automate supported PPPwn setups. **PS4JbEmu** was mentioned in the original discussion as an automation project; verify its actual maintained repository, supported hardware, and firmware before relying on that name.

Rest Mode can be convenient, but crashes and plugin/application incompatibilities are possible. The reviewed GoldHEN notes explicitly mention Rest Mode issues with some applications. Do not unplug a console while it is suspended.

Treat “permanent PS4 CFW,” universal-firmware installers, or paid unlocking claims as unverified unless backed by inspectable releases from established developers. A demonstration of automatic relaunch is not proof of persistence.

## 10. Practical operating precautions

- **Keep backups outside the console.** A kernel panic, failed storage device, or destructive setup operation can lose data independently of firmware compatibility.
- **Prefer a controlled local network.** “No internet required” is not always “no network required.” Vue is a concrete example.
- **Keep homebrew services private.** Do not expose FTP, payload loaders, or similar console services to the public internet.
- **Expect trade-offs from staying on old firmware.** Newer games, patches, PSN access, and online services may require later software. Homebrew compatibility does not guarantee official-service access or freedom from account/console restrictions.
- **Recheck documentation before changing anything.** Preserve working exploit files, payload versions, and relevant setup backups so that a disappearing public host does not strand the setup.

## Learn more

Primary project documentation is more useful for compatibility than an undated “best jailbreak” video. Read the support table and release notes for the actual version being used.

| Resource | Why it is useful |
|---|---|
| [Sony: upgrade the PS4 HDD](https://www.playstation.com/en-us/support/hardware/ps4-upgrade-hdd/) | Official physical replacement and system-reinstallation guidance. Do not substitute its current firmware download for a specifically required older recovery package. |
| [Sony: PS4 external HDD support](https://www.playstation.com/en-us/support/hardware/ps4-external-hdd-support/) | Explains extended storage and moving applications between internal and external drives. |
| [PSFree/Lapse repository](https://github.com/Al-Azif/psfree-lapse) | Distinguishes vulnerability scope from the tested firmware range. |
| [Vue After Free repository](https://github.com/Vuemony/vue-after-free) | Documents supported chains, network requirements, setup alternatives, destructive restore warnings, and recovery. |
| [pOOBs4 repository](https://github.com/ChendoChap/pOOBs4) | Original 9.00 USB-based implementation, operational requirements, and USB precautions. |
| [PPPwn repository](https://github.com/TheOfficialFloW/PPPwn) | Explains the Ethernet-based exploit and lists implemented firmware support. |
| [GoldHEN repository](https://github.com/GoldHEN/GoldHEN) and [release notes](https://github.com/GoldHEN/GoldHEN/releases) | Authoritative feature list, supported firmware, payload changes, and known issues. |
| [PlayStation 4 system-software history](https://en.wikipedia.org/wiki/PlayStation_4_system_software) | Background chronology; check cited release announcements when an exact date matters. |
| [Digital Foundry: CUH-7200 review](https://www.digitalfoundry.net/articles/digitalfoundry-2018-playstation-4-pro-cuh-7200-review) | Hardware-revision and noise comparison, separate from exploit compatibility. |

## Glossary

| Français | English | 日本語 | Meaning in this note |
|---|---|---|---|
| Logiciel système / micrologiciel | System software / firmware | システムソフトウェア / ファームウェア | Console system version, such as 9.00 or 10.50. |
| Révision matérielle | Hardware revision | ハードウェアリビジョン | Physical model/revision identified by a CUH number. |
| Logiciel amateur | Homebrew | 自作ソフト | Community-developed console software. |
| Débridage | Jailbreak | 脱獄 / ジェイルブレイク | Exploitation and modifications used to bypass normal software restrictions. |
| Espace utilisateur | Userland / user space | ユーザー空間 | Application-level execution, distinct from kernel privilege. |
| Noyau | Kernel | カーネル | Privileged core of the operating system. |
| Faille de sécurité | Vulnerability | 脆弱性 | A flaw that can enable unintended behavior or access. |
| Exploitation d'une faille | Exploit | エクスプロイト | Code or technique that uses a vulnerability. |
| Point d'entrée | Entry point | 侵入経路 / エントリーポイント | Initial route into the target, such as a browser or application. |
| Élévation de privilèges | Privilege escalation | 権限昇格 | Moving from restricted access to greater privileges. |
| Charge utile | Payload | ペイロード | Code loaded through an exploit, such as a HEN. |
| Activateur de logiciels amateurs | Homebrew enabler (HEN) | 自作ソフト実行機能（HEN） | Payload enabling compatible homebrew functions; GoldHEN is one implementation. |
| Hôte d'exploitation | Exploit host | エクスプロイト配信ホスト | Website or local server distributing exploit files and an interface. |
| Auto-hébergement | Self-hosting | セルフホスティング | Serving the required files from equipment under local control. |
| Paquet d'installation | Installation package (.pkg) | インストールパッケージ | Software container whose usability also depends on compatibility and licensing. |
| Réinitialisation d'usine | Factory reset | 初期化 / 工場出荷時設定へのリセット | Erasure/reset of console data, not a firmware rollback. |
| Rétrogradation | Downgrade | ダウングレード | Moving to an older firmware, normally blocked through ordinary update procedures. |
| Fichier de réinstallation | Recovery / reinstallation file | 再インストールファイル | Full system package used to rebuild the installation. |
| Disque dur | Hard disk drive (HDD) | ハードディスクドライブ | Mechanical storage device. |
| Disque à mémoire flash | Solid-state drive (SSD) | ソリッドステートドライブ | Flash-based storage device. |
| Stockage étendu | Extended storage | 拡張ストレージ | External drive formatted by the PS4 for application storage. |
| Mode repos | Rest Mode | スタンバイモード | Suspend state that may preserve the active jailbreak. |
| Démarrage à froid | Cold boot | コールドブート | Starting after full power-off; requires re-exploitation in these setups. |
| Micrologiciel personnalisé persistant | Persistent custom firmware (CFW) | 永続型カスタムファームウェア | Modified firmware remaining effective across complete power cycles. |
| Panique du noyau | Kernel panic | カーネルパニック | Critical system crash, a possible failure mode during exploitation. |
| Somme de contrôle | Checksum | チェックサム | Value used to detect a corrupted or mismatched file. |
