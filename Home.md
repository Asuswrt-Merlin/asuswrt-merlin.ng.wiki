# Official Asuswrt-Merlin Documentation Wiki

Asuswrt-Merlin is a custom firmware designed for ASUS routers.

**Quick links:**&ensp;[About](#about)&ensp;&puncsp;●
&emsp13;[Usage](#usage)&ensp;&puncsp;●
&emsp13;[OpenVPN](#openvpn)&ensp;&puncsp;●
&emsp13;[Software repositories](#external-software-repositories)&ensp;&puncsp;●
&emsp13;[Development](#development)&ensp;&puncsp;●
&emsp13;[Networking](#networking-howto-and-guides)&ensp;&puncsp;●
&emsp13;[Miscellaneous How-Tos](#misc-howto-and-guides)&ensp;&puncsp;●
&emsp13;[Reference](#reference)

---

> [!NOTE]
> This documentation, as with any wiki, is a perpetual work-in-progress. Most of
> the content is contributed by the community – anyone with a GitHub account can
> edit it.

💡 **<u>Please be advised:</u>** 💡

- _For your safety, external links are indicated by this icon: 🔗_
- _Many links here have extra contextual information available as tooltips that
  appear by hovering the mouse pointer over them._

## About

- [About Asuswrt and Asuswrt-Merlin][About]
- [Features] 🔗
- [Screenshots] 🔗
- [Supported devices](/RMerl/asuswrt-merlin.ng/wiki/Supported-Devices)
- [Installation]
- Changelogs:
  + 3006 branch (built on top of Asuswrt 5.0):
    * [102 series][Changes-102] 🔗
  + 3004 branch (built on top of Asuswrt 4.0):
    * [388 series][Changes-388] 🔗
    * [386 series][Changes-386] 🔗
  + 3003 branch (where it all started, 2012–2018):
    * [380 series)][Changes-380] 🔗
- [Restoring the stock Asuswrt firmware][Reverting]

## Usage

1. [User scripts](/RMerl/asuswrt-merlin.ng/wiki/User-scripts)
1. [JFFS](/RMerl/asuswrt-merlin.ng/wiki/JFFS)
1. [Customizing configuration files](/RMerl/asuswrt-merlin.ng/wiki/Custom-config-files)
1. [DDNS Services](/RMerl/asuswrt-merlin.ng/wiki/DDNS-services)
1. [Custom DDNS support](/RMerl/asuswrt-merlin.ng/wiki/Custom-DDNS)
1. [SSH](/RMerl/asuswrt-merlin.ng/wiki/SSH)
1. [Scheduled tasks (Cron jobs)](/RMerl/asuswrt-merlin.ng/wiki/Scheduled-tasks-(cron-jobs))
1. [Enhanced traffic monitoring](/RMerl/asuswrt-merlin.ng/wiki/Enhanced-Traffic-monitoring)
1. [Adjustable TCP/IP connection tracking setting](/RMerl/asuswrt-merlin.ng/wiki/Adjustable-TCPIP-connection-tracking)
1. [Mounting remote CIFS shares](/RMerl/asuswrt-merlin.ng/wiki/Mounting-remote-CIFS-shares)
1. [Disk Spindown when idle](/RMerl/asuswrt-merlin.ng/wiki/Disk-Spindown-when-idle)
1. [NFS Exports](/RMerl/asuswrt-merlin.ng/wiki/NFS-Exports)
1. [DNS Director](/RMerl/asuswrt-merlin.ng/wiki/DNS-Director)
1. [Using a custom webui/FTP SSL certificate](/RMerl/asuswrt-merlin.ng/wiki/Custom-SSL-certificates)
1. [Wi-Fi Radar](/RMerl/asuswrt-merlin.ng/wiki/Wi-Fi-Radar)
1. [DNS Privacy](/RMerl/asuswrt-merlin.ng/wiki/DNS-Privacy) (DNS-over-TLS)
1. [AiMesh](/RMerl/asuswrt-merlin.ng/wiki/AiMesh)
1. [AMTM - Asuswrt-Merlin Terminal Menu](/RMerl/asuswrt-merlin.ng/wiki/AMTM)
1. [Policy-based routing through VPN Director](/RMerl/asuswrt-merlin.ng/wiki/VPN-Director)

## OpenVPN

1. [About OpenVPN](/RMerl/asuswrt-merlin.ng/wiki/About-OpenVPN)
1. [Setting up OpenVPN](/RMerl/asuswrt-merlin.ng/wiki/Configuring-OpenVPN)
1. [Generating certs with Easy-RSA](/RMerl/asuswrt-merlin.ng/wiki/Generating-OpenVPN-keys-using-Easy-RSA)
1. [Policy-based routing (Before version 386.3)](/RMerl/asuswrt-merlin.ng/wiki/Policy-based-routing)
1. [Policy-based routing - manual method **v380.xx firmware or later** now **DEPRECATED**](/RMerl/asuswrt-merlin.ng/wiki/Policy-based-routing-(manual-method))
1. [Policy-based Port (or MAC address) routing - manual method](/RMerl/asuswrt-merlin.ng/wiki/Policy-based-Port-routing-(manual-method))
1. [Static ip for OpenVPN clients](https://github.com/RMerl/asuswrt-merlin.ng/wiki/Static-ip-for-OpenVPN-clients)

## External software repositories

### Entware

1. [Setting up Entware](/RMerl/asuswrt-merlin.ng/wiki/Entware)
1. [Installing Transmission through Entware](/RMerl/asuswrt-merlin.ng/wiki/Installing-Transmission-through-Entware)
1. [Lighttpd web server with PHP support through Entware](/RMerl/asuswrt-merlin.ng/wiki/Lighttpd-web-server-with-PHP-support-through-Entware)
1. [Installing RTorrent through Entware](https://github.com/Entware-ng/Entware-ng/wiki/Using-Rtorrent) 🔗
1. [Installing Deluge through Entware](/RMerl/asuswrt-merlin.ng/wiki/Installing-Deluge-through-Entware)
1. [Webcam video surveillance Entware](http://www.hqt.ro/webcam-video-surveillance-via-mjpg-streamer-entware/) 🔗

### Chroot Debian

1. [Plex Media Server on Arm Routers](http://www.hqt.ro/plex-media-server-through-debian-arm/) 🔗 ([Accessed by The Wayback Machine](https://web.archive.org/web/20230130003657/https://hqt.ro/plex-media-server-through-debian-arm/)) 
1. [Plex Media Server on Armhf (RT-AX58U etc.) Routers](https://web.archive.org/web/20230512030731/https://hqt.ro/plex-media-server-on-asuswrt-armhf-routers/) 🔗 (accessed by the The Wayback Machine)
1. [Debian 12 Bookworm + Plex Media Server (Asus RT-AX86S)](https://www.snbforums.com/threads/debian-12-bookworm-plex-media-server-asus-rt-ax86s.86175/) 🔗*
*the most up-to-date guide, written for Arm64 routers, but works for Armhf too, just change to your processor architecture when installing debian through debootstrap)
1. [Minidlna Upnp Media Server through debian](/RMerl/asuswrt-merlin.ng/wiki/Media-Server-through-debian) (link list)

## Development

1. [Download the latest source code from GitHub](/RMerl/asuswrt-merlin.ng/wiki/Download-the-latest-source-code-from-GitHub)
1. [Compile from source](https://github.com/RMerl/asuswrt-merlin.ng/wiki/Compile-Firmware-from-source)
1. Setting up a virtual machine for building:
   1. [Setting up a build VM under WSL2](/RMerl/asuswrt-merlin.ng/wiki/Setting-up-Build-VM-under-WSL2)
   1. [Setting up a build VM under Multipass](/RMerl/asuswrt-merlin.ng/wiki/Setting-up-Build-VM-under-Multipass)
   1. [Setting up a build VM in Docker](/RMerl/asuswrt-merlin.ng/wiki/Setting-up-Build-VM-in-Docker)
1. [Apply patches to source files](/RMerl/asuswrt-merlin.ng/wiki/Applying-patches-to-source-files)
1. [Addons API](/RMerl/asuswrt-merlin.ng/wiki/Addons-API)
1. **_OBSOLETE build instructions for older Linux versions_**:
   1. [Compile from source using Ubuntu](/RMerl/asuswrt-merlin.ng/wiki/OBSOLETE-Compile-Firmware-from-source-using-Ubuntu)
   1. [Compile from source using Linux Mint](/RMerl/asuswrt-merlin.ng/wiki/OBSOLETE-Compile-Firmware-from-source-using-Linux-Mint)
   1. [Compiling from source using a Debian-based Linux Distribution](/RMerl/asuswrt-merlin.ng/wiki/OBSOLETE-Compiling-Firmware-from-source-using-a-Debian-based-Linux-Distribution)

## Networking HowTo and Guides

1. [Iptables tricks and tips](/RMerl/asuswrt-merlin.ng/wiki/Iptables-tips)
1. [How to use Adblock Plus filter subscriptions to provide advertisement filtering to devices](/RMerl/asuswrt-merlin.ng/wiki/How-to-use-Adblock-Plus-filter-subscriptions-to-provide-advertisement-filtering-to-devices)
1. [Secure DNS queries using DNSCrypt](/RMerl/asuswrt-merlin.ng/wiki/Secure-DNS-queries-using-DNSCrypt)
1. [Setting up an IPv6 tunnel through Hurricane Electric](/RMerl/asuswrt-merlin.ng/wiki/IPv6-tunnelling)
1. [How to dedicate SSID for VPN and SSID for regular ISP using OpenVPN](/RMerl/asuswrt-merlin.ng/wiki/How-to-setup-SSID-for-VPN-and-SSID-for-Regular-ISP-using-OpenVPN.)
1. [How to use ipset to block connections](/RMerl/asuswrt-merlin.ng/wiki/Using-ipset)
1. [Link Aggregation Setup](/RMerl/asuswrt-merlin.ng/wiki/Link-Aggregation)
1. [Access modem Web UI on WAN port (no script)](/RMerl/asuswrt-merlin.ng/wiki/Access-modem-Web-UI-on-WAN-port-(no-script))
1. [Enforce the use of Google Safesearch on your LAN](/RMerl/asuswrt-merlin.ng/wiki/Enforce-Safesearch)
1. [How to have dedicated DHCP options bind to a specific SSID](/RMerl/asuswrt-merlin.ng/wiki/How-to-have-dedicated-DHCP-options-bind-to-a-specific-SSID)
1. [Custom domains with dnsmasq](/RMerl/asuswrt-merlin.ng/wiki/Custom-domains-with-dnsmasq)
1. [How to use Adblock using Pixelserv](https://github.com/RMerl/asuswrt-merlin.ng/wiki/How-to-use-Adblock-using-Pixelserv)
1. [How to block scanners, bots, malware, ransomware](https://github.com/RMerl/asuswrt-merlin.ng/wiki/How-to-block-scanners,-bots,-malware,-ransomware)
1. [Adaptive QoS Optimization](/RMerl/asuswrt-merlin.ng/wiki/Adaptive-QoS-Optimization)
1. [Installing Tailscale through Entware](/RMerl/asuswrt-merlin.ng/wiki/Installing-Tailscale-through-Entware)

## Misc HowTo and Guides

1. [Email notification from your router](/RMerl/asuswrt-merlin.ng/wiki/Sending-Email)
1. [WOL Script Wake Up Your Webserver On Internet Traffic](/RMerl/asuswrt-merlin.ng/wiki/WOL-Script-Wake-Up-Your-Webserver-On-Internet-Traffic)
1. [Scheduled LED control](/RMerl/asuswrt-merlin.ng/wiki/Scheduled-LED-control)
1. [How to make a NTFS usb hdd running more stable as media server, by ChrisR](/RMerl/asuswrt-merlin.ng/wiki/How-to--NTFS-usb-hdd-was-not-running-stable-as-media-server)
1. [Network Image Scanning With Sane](/RMerl/asuswrt-merlin.ng/wiki/Network-Scanning-With-Sane)
1. [Delay start of minidlna to wait for the USB disk mount](/RMerl/asuswrt-merlin.ng/wiki/delay-start-of-minidlna-to-wait-for-the-USB-disk-mount)
1. [Setting-up-FreeRadius2-through-Entware](/RMerl/asuswrt-merlin.ng/wiki/Setting-up-FreeRadius2-through-Entware)
1. [User NVRAM Save/Restore](/RMerl/asuswrt-merlin.ng/wiki/NVRAM-Save-Restore-Utility)
1. [Transfer (sync) a backup to a remote location using Rsync through a SSH tunnel between 2 Asus routers](/RMerl/asuswrt-merlin.ng/wiki/Transfer-(sync)-a-backup-to-a-remote-location-using-Rsync-through-a-SSH-tunnel-between-2-Asus-routers)
1. [Setting a random password for guest wifi](/RMerl/asuswrt-merlin.ng/wiki/Setting-a-random-password-for-guest-wifi)
1. [Guest WIFI QR code generator for display on local network webpage (visible from TV, smartphones...) and random password rotation](/RMerl/asuswrt-merlin.ng/wiki/Guest-WIFI-QR-code-generator-for-display-on-local-network-webpage-(visible-from-TV,-smartphones...)-and-random-password-rotation)
1. [Tinc VPN on AsusWRT-Merlin](http://nwgat.ninja/tinc-vpn-on-asuswrt-merlin/) 🔗
1. [LUKS Encrypted USB Drive HOWTO](LUKS-Encrypted-USB-Drive-HOWTO)
1. [USB Disk Check at Boot](/RMerl/asuswrt-merlin.ng/wiki/USB-Disk-Check-at-Boot)
1. [USB Disk Check at Boot or Hot Plug (improved version)](https://github.com/RMerl/asuswrt-merlin.ng/wiki/USB-Disk-Check-at-Boot-or-Hot-Plug-(improved-version))
1. [Minidlna - Common Issues & Solutions](/RMerl/asuswrt-merlin.ng/wiki/Minidlna-‐-Common-Issues-&-Solutions)
1. [pyTivo - How-To Guide](/RMerl/asuswrt-merlin.ng/wiki/pyTivo-on-AsusWRT-Merlin-Router-‐-How-To-Guide)
1. [Setting up an NTP time server for your LAN](/RMerl/asuswrt-merlin.ng/wiki/Setting-up-an-NTP-time-server-for-your-LAN)
1. [Disk formatting](/RMerl/asuswrt-merlin.ng/wiki/Disk-formatting)
1. [Change the webui language](/RMerl/asuswrt-merlin.ng/wiki/Change-the-webui-language-when-it's-factory-locked)
1. [Restart WAN interface when internet is down](/RMerl/asuswrt-merlin.ng/wiki/Restart-WAN-interface-when-internet-is-down)
1. [Installing and running openSSH on Merlin](/RMerl/asuswrt-merlin.ng/wiki/Installing-and-running-openSSH-on-Merlin)
1. [Enable PXE booting into netboot.xyz](/RMerl/asuswrt-merlin.ng/wiki/Enable-PXE-booting-into-netboot.xyz)

## Reference

1. [FAQ](/RMerl/asuswrt-merlin.ng/wiki/FAQ)
1. [Credits](/RMerl/asuswrt-merlin.ng/wiki/Credits/)
1. [Contact](/RMerl/asuswrt-merlin.ng/wiki/Contact/)
1. [Disclaimer](/RMerl/asuswrt-merlin.ng/wiki/Disclaimer/)
1. [Privacy](/RMerl/asuswrt-merlin.ng/wiki/Privacy-disclosure)

[About]: /RMerl/asuswrt-merlin.ng/wiki/About-Asuswrt/
  "The history of custom firmware by RMerlin and its relationship to ASUS"
[Changes-380]: https://www.asuswrt-merlin.net/changelog-380
  "The original development series, active from 2012 to 2018."
[Changes-386]: https://www.asuswrt-merlin.net/changelog-386
  "An alternative release track for the primary development series, final release on November 2024."
[Changes-388]: https://www.asuswrt-merlin.net/changelog
  "The primary development series since November 2017; chances are this is what you want."
[Changes-102]: https://www.asuswrt-merlin.net/changelog-3006
  "Built on top of Asuswrt 5.0 since July 2024; only available for select high-end models."
[Features]: https://www.asuswrt-merlin.net/features
  "A list of all of the added and enhanced functionality in Merlin"
[Installation]: /RMerl/asuswrt-merlin.ng/wiki/Installation/
  "Upgrading from stock Asuswrt firmware to Merlin in three easy steps"
[Reverting]: /RMerl/asuswrt-merlin.ng/wiki/Reverting/
  "Restoring your ASUS router to the factory state with stock Asuswrt firmware"
[Screenshots]: https://www.asuswrt-merlin.net/screenshots
  "Example images of the Merlin interface"
