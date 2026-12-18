# Getting a PS4

**TLDR;** I bought 29,999 JPY PS4 Pro 2TB FW 11.52 on Mercari on october 6 2026.

**IMPORTANT**: firmware must be at most FW13 (September 2025). Best is FW9 (2021).

- PS4 Pro Mercari 2026 : between 18 and 30 thousand yen.
- Suruga-ya (akiba shop and more): https://www.suruga-ya.jp/product/other/107101488
- A PS4 Pro 2TB more silent is CUH-7200CB01, see on [Mercari](https://jp.mercari.com/search?keyword=7200CB01&sort=score)


```
ファームウェアのバージョンを教えていただけますか？
```


```
コメント失礼いたします。 こちらの端末のファームウェア（システムソフトウェア）のバージョン、または最後にアップデートされた日時を教えていただけますでしょうか？ よろしくお願いいたします。
```


```
コメント失礼いたします。  
こちらの端末のファームウェア（システムソフトウェア）のバージョン、または最後にアップデートされた日時を教えていただけますでしょうか？  
また、確認の際はシステムソフトウェアをアップデートしないようお願いいたします。  
よろしくお願いいたします。
```

To say I'll buy depending on the version
```
バージョンによっては、確認でき次第、すぐに購入させていただきたいと考えております。
```

To add pics of the console
```  
もし可能でしたら、実際の本体の写真も何枚か掲載していただけますと幸いです。 
```


```
コメント失礼いたします。  
こちらの端末のファームウェア[[PS4 and Playstation exclusive games]]（システムソフトウェア）のバージョン、または最後にアップデートされた時期（おおよそ何年何月頃か）を教えていただけますでしょうか？ 
バージョンによっては、確認でき次第、すぐに購入させていただきたいと考えております。 
また、確認の際はシステムソフトウェアをアップデートしないようお願いいたします。  
よろしくお願いいたします。
```


See [[PS4 and Playstation exclusive games]] and [[process]]

Website:
- https://www.cfwaifu.com/ps4/ (hacking guide) (lloks very old)
- Github hosted guide: https://github.com/ps4guide/Guide_PS4 (old)
- Up to date guides : https://www.youtube.com/@MODDEDWARFARE
- 2026 guide: https://www.ps4home.com/ps4-jailbreak/
- Guide for FW11: https://www.wikihow.com/Jailbreak-PS4
- Amazing easy guide: https://consolemods.org/wiki/PS4:Standard_Jailbreak
- Homebrew app store: https://pkg-zone.com/
- 


# Firmware 11.52

What worked so far: No connection settings, just use browser and go to `http://webkitty.arabpixel.net`. Then it installs GoldHen, and you can install game pkg etc.

## Internet Settings

|     |                                                                                                                                                                                                                                                                                      |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|     | For some people, their Internet Provider will block DNS’s, thus not allowing you to use the DNS. If you are one of those people, please use the [ALTERNATIVE GUIDE.](https://consolemods.org/wiki/PS4:Alternative_Methods_of_Jailbreaking "PS4:Alternative Methods of Jailbreaking") |

Navigate to Settings > Network > Check Connect to the Internet, then `Set Up Internet Connection` and:

1. Connection: Wi-Fi or LAN cable
2. Set Up: Custom
3. IP Address: Automatic
4. DHCP Host Name: Do Not Specify
5. DNS Settings: Manual
6. Primary DNS: 62.210.38.117 (leave the secondary blank as it is)
    - Explanation: This DNS will redirect you to a [jailbreak website](http://es7in1.site/ps4/index.php) and block all Sony servers.
7. MTU Settings: Automatic
8. Proxy Server: Do Not Use
9. Test the internet connection. If you get an IP address, it's working.
    - The internet connection failing does not indicate that it actually cannot connect to the internet, it just means the PS4 cannot communicate with Sony's servers, which is the point of the DNS.

If you later decide to go online, follow the [Blocking OFW Updates](https://consolemods.org/wiki/PS4:Blocking_OFW_Updates "PS4:Blocking OFW Updates") guide to stop game and firmware updates even if a DNS is not an option for you. There are alternatives in the [Alternative Methods of Jailbreaking](https://consolemods.org/wiki/PS4:Alternative_Methods_of_Jailbreaking "PS4:Alternative Methods of Jailbreaking") page.

## WebKitty (6.70-13.52)

Using these instructions don't require the above DNS, though it's still recommended since it blocks updates.

1. Open the PS4 browser.
2. Access Webkitty with either [webkitty.arabpixel.net](http://webkitty.arabpixel.net/), or [webkitty.free.nf](https://webkitty.free.nf/?i=1). It would be a good idea to bookmark the page as well.
3. Allow caching to reach 100%, After completion you'll be redirected automatically.
4. Pick GoldHEN or HEN, then press the `Start` button on the page and wait for the notification of GoldHEN or HEN being loaded. You won't need internet the next time you want to jailbreak your console.
    - If you get not enough memory press OK then press `Start` again.
    - If the page is stuck, press back and press `Start` again.
    - If the console freezes or goes to a black screen, hold down the power button until it shuts down #then boot and retry. See below for more.
5. For recommendations on what to do next, see [Recommended Setup](https://consolemods.org/wiki/PS4:Recommended_Setup "PS4:Recommended Setup").

## Troubleshooting

- An error "Not enough memory" appears.
    - It's a common error. Keep pressing OK until you pass it.
- The PS4 just shutdown/rebooted itself.
    - Another common error. Do not worry, reboot and try again.
- I rebooted the PS4, and now I can't launch my games/apps.
    - Jailbreaking is not persistent/permanent, and as a result you need to re-jailbreak your PS4 every time you reboot/shut down your PS4. As an alternative, you can put your PS4 on rest mode, and you don't need to re-jailbreak.
- Will my PS4 die from doing this?
    - No, even forced reboots won't kill your PS4.


***

3. Installing games  
- download .pkg  
- discount in the root of the flash drive/external hard disc  
- go to the console menu in Settings -> Debug Settings -> Games -> Package Installer and install downloaded .pkg

***

# Creating game package

https://consolemods.org/wiki/PS4%3ARipping_PS4_Game_Backups

### Dumping the game on USB storage

Turn PS4 ON
Open ItemzFlow
Find game, press X
Choose "sauvegarder" that is "dump" in English, then save all (first option), then wait... 
In the end make sure you say "oui" to generate the GP4 file for package.
### Building the dumped contents into a FAKE pkg

1. Insert the HDD back to a PC. You should have a few folders and a .complete file. You can remove the .complete file.
2. Download and extract:
    - [FAKE PKG Tools](https://github.com/CyB1K/PS4-Fake-PKG-Tools-3.87/archive/refs/heads/main.zip)  <----- This, on Windows
    - [LibOrbisPKG](https://github.com/maxton/LibOrbisPkg/releases/tag/v0.2) - homebrew alternative also for MacOS and Linux

3. Open orbis-pub-gen.exe.
4. Select the CUSAxxx-app.gp4/CUSAxxx.gp4 previously made and select Build. Set the output folder and select Build again.
5. For the game patch select the CUSAxxx-patch.gp4//CUSAxxx.gp4 previously made.
6. Then click on the Setting with a gear at the top left and go to the option Patch and at Application Package select the base game pkg then press OK (select the base game pkg even if you see the field has an auto generated path)
7. After that select Build. Set the output folder and select Build again.

- Install the pkg/s on your PS4 via Settings > GoldHEN > Package Installer or Debug Settings (if desired).

---
#hacking #pirate #console #videogames 