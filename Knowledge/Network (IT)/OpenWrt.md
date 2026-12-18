# Notes

## What is it

[Official website](https://openwrt.org/)
> The OpenWrt Project is a Linux operating system targeting embedded devices. Instead of trying to create a single, static firmware, OpenWrt provides a fully writable filesystem with package management. This frees you from the application selection and configuration provided by the vendor and allows you to customize the device through the use of packages to suit any application. For developers, OpenWrt is the framework to build an application without having to build a complete firmware around it; for users this means the ability for full customization, to use the device in ways never envisioned.

([wikipedia](https://en.wikipedia.org/wiki/OpenWrt))

## Compatible routers

Can download OpenWrt firmware for specific routers
- For my old ASUS RT-AC68U ([get](https://firmware-selector.openwrt.org/?version=24.10.0&target=bcm53xx%2Fgeneric&id=asus_rt-ac68u))
- Sadly, not available for ASUS RT-BE92U as of 2025-04-14
- Sadly, not available for NEC Aterm WX11000T12 as of 2025-04-14

Some routers apparently come with OpenWrt pre-installed, [see official list](https://openwrt.org/docs/guide-user/installation/openwrt-as-stock-firmware).
- GL iNet Flint 2 Wi-Fi 6 AX6000 Home Router ([official](https://www.gl-inet.com/products/gl-mt6000/)) ([amz](https://www.amazon.co.jp/-/en/GL-MT6000-Wireless-Multi-Gigport-WireGuard-Technology/dp/B0CQLPQP48)) ([mercari](https://jp.mercari.com/search?keyword=GL%20iNet%20Flint%202))

6 Best OpenWrt Routers of 2025 ([webpage](https://www.homeowner.com/connectivity/routers/best-openwrt-routers))

## Compatibility with Japanese IPv6 stuff

DS-Lite stands for Dual-Stack Lite.
Seems like DS-Lite IPv6 is working on OpenWrt ([source1](https://lists.openwrt.org/pipermail/openwrt-devel/2024-February/042276.html))
Deployment with Dual-Stack Lite (DS-Lite) and lesson learned about CPEs on IPv6 network ([PDF](https://conference.apnic.net/data/39/5-mf-motohashi-201503-apricot-dslite-deployment_1425422341.pdf))

This guy on github published how he made his OpenWrt work on MAP-E ipv6 in Japan ([github](https://github.com/fakemanhk/openwrt-jp-ipoe))

Configure IPv4 over IPv6 (DS-Lite, static IP) on OpenWrt ([wiki, 2023](https://w.atwiki.jp/ddwrt_openwrt/pages/159.html))

Mini-tutorial: IPv6 with DHCPv6 on Asahi Net & OpenWRT ([blog, 2024](https://www.milanvit.net/post/mini-tutorial-ipv6-with-dhcpv6-on-asahi-net-openwrt/))
> Otherwise, getting DS-Lite up and running for a test run was a breeze, one just had to install the ds-lite package, restart the device, then add a new connection of DS-Lite type, specify that the AFTR address is dslite.v6connect.net (or 2001:c28:5:301::11)

Install OpenWrt on a 1,000 yen router and make it usable with DS-Lite ([tutorial](https://wifi-manual.net/openwrt-dslite-settings/))

## Competitor

Compared to DD-WRT, OpenWRT provides more control over a router but at the expense of simplicity. The former requires adequate knowledge to use properly and fully exploit its potential, whereas the latter does not.

# References

- Google: https://www.google.com/search?q=OpenWrt
- DuckDuckGo: https://duckduckgo.com/?q=OpenWrt
- Youtube: https://www.youtube.com/results?search_query=OpenWrt
- Reddit: https://www.reddit.com/search?q=OpenWrt

- [F-Droid](https://f-droid.org/fr/packages/): https://search.f-droid.org/?q=OpenWrt
- Google Play: https://play.google.com/store/search?q=OpenWrt&c=apps
- Apple store: https://www.apple.com/fr/search/OpenWrt
- Microsoft store: https://www.microsoft.com/fr-wf/search/explore?q=OpenWrt

- Internet Archive: https://archive.org/search?query=OpenWrt
- Audio Torrent: https://audiostorrent.com/?s=OpenWrt
- PirateBay: https://thepiratebay.org/search.php?q=OpenWrt&search=Pirate+Search&page=0&orderby=
- RUTracker: https://rutracker.org/forum/tracker.php?nm=OpenWrt
- 1337X: https://x1337x.cc/search/OpenWrt/1/
- Rutor: https://www.rutor.info/search/OpenWrt
- DuckDuckGo torrent: https://duckduckgo.com/?q=OpenWrt+torrent
- DuckDuckGo mod apk: https://duckduckgo.com/?q=OpenWrt+mod+apk

***
#media/software #router #network 