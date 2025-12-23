# Official Asuswrt-Merlin Documentation Wiki

Asuswrt-Merlin is a custom firmware designed for ASUS routers.

**Quick links:**&ensp;[About](#about)&ensp;&puncsp;●
&emsp13;[Usage](#usage)&ensp;&puncsp;●
&emsp13;[OpenVPN](#openvpn)&ensp;&puncsp;●
&emsp13;[Software repositories](#external-software-repositories)&ensp;&puncsp;●
&emsp13;[Networking](#networking-how-tos-and-guides)&ensp;&puncsp;●
&emsp13;[Miscellaneous guides](#miscellaneous-how-tos-and-guides)&ensp;&puncsp;●
&emsp13;[Development](#development)&ensp;&puncsp;●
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
- [Supported devices][deviceSupport]
- [Installation]
- [FAQ]
- [Reverting to the stock Asuswrt firmware][Reverting]

### Changelogs

- 3006 branch (built on top of Asuswrt 5.0):
  + [102 series][Changes-102] 🔗
- 3004 branch (built on top of Asuswrt 4.0):
  + [388 series][Changes-388] 🔗
  + [386 series][Changes-386] 🔗
- 3003 branch (where it all started, 2012–2018):
  + [380 series][Changes-380] 🔗

## Usage

- [AiMesh]
- [AMTM: Asuswrt-Merlin Terminal Menu][AMTM]
- [Custom configuration files][customConfig]
- [Custom SSL/TLS certificates (WebUI/FTP)][tlsCertificates]
- [Enhanced traffic monitoring][trafficMonitor]
- [Scheduled tasks][cronJobs] (`cron` jobs)
- [SSH]
- [User scripts][userScripts]
- [VPN Director][vpnDirector]<br />
  &emsp;_See also: [§ Policy-based routing](#policy-based-routing)_
- [Wi-Fi Radar][wifiRadar]

### DNS

- [DNS Director][dnsDirector]
- [DNS Privacy][dnsPrivacy] (DNS-over-TLS)
  + [DNSCrypt (query encryption)][dnsCrypt]
- [Dynamic DNS (DDNS)][DDNS]
  + [Custom DDNS service support][customDDNS]

### File storage

- [Disk spindown at idle][diskSpindown]
- [JFFS persistent on-board storage][jffsPartition]
- [Mounting remote CIFS/SMB shares][cifsMount]
- [Network File System (NFS) exports][nfsExports]

## OpenVPN

- [About OpenVPN][openVpnAbout]
- [Configuration / Getting Started][openVpnConfiguration]
- [Key/certificate generation using Easy-RSA][openVpnKeygen]
- [Static IP addresses for clients][openVpnStaticIp]

### Policy-based routing

- [For versions 386.3 and older][pbr-386]
- [Port-/MAC address-based routing: Manual method][pbrManual]
- **DEPRECATED:**
  + [~Manual method for **v380.xx firmware or later**~][pbr-380]

## External software repositories

### Entware

- [What is Entware?][entwareAbout] 🔗
- [Setting up Entware][entwareSetup]

#### Software-specific guides

- BitTorrent download managers:
  + [Deluge][entwareDeluge]
  + [RTorrent][entwareRtorrent] 🔗
  + [Transmission][entwareTransmission]
- [Lighttpd][entwareLighttpd] (web server w/ PHP support)
- [MJPG Streamer][entwareMjpg] 🔗 (security webcam monitoring) _* archived at
  the Wayback Machine_
- [Tailscale][entwareTailscale] (mesh VPN service)

### Debian Chroot

1. [Plex Media Server on Arm Routers](http://www.hqt.ro/plex-media-server-through-debian-arm/) 🔗 ([Accessed by The Wayback Machine](https://web.archive.org/web/20230130003657/https://hqt.ro/plex-media-server-through-debian-arm/))
1. [Plex Media Server on Armhf (RT-AX58U etc.) Routers](https://web.archive.org/web/20230512030731/https://hqt.ro/plex-media-server-on-asuswrt-armhf-routers/) 🔗 (accessed by the The Wayback Machine)
1. [Debian 12 Bookworm + Plex Media Server (Asus RT-AX86S)](https://www.snbforums.com/threads/debian-12-bookworm-plex-media-server-asus-rt-ax86s.86175/) 🔗*
*the most up-to-date guide, written for Arm64 routers, but works for Armhf too, just change to your processor architecture when installing debian through debootstrap)
1. [Minidlna Upnp Media Server through debian](/RMerl/asuswrt-merlin.ng/wiki/Media-Server-through-debian) (link list)

## Networking: How-Tos and Guides

- [Adaptive QoS optimization][adaptiveQos]
- [Dnsmasq: Custom domain routing](/RMerl/asuswrt-merlin.ng/wiki/Custom-domains-with-dnsmasq)
- [Iptables firewall: Tips and tricks](/RMerl/asuswrt-merlin.ng/wiki/Iptables-tips)
- [TCP/IP connection tracking: Adjustable settings][conntrack]
- [How to use Adblock Plus filter subscriptions to provide advertisement filtering to devices](/RMerl/asuswrt-merlin.ng/wiki/How-to-use-Adblock-Plus-filter-subscriptions-to-provide-advertisement-filtering-to-devices)
- [Setting up an IPv6 tunnel through Hurricane Electric](/RMerl/asuswrt-merlin.ng/wiki/IPv6-tunnelling)
- [How to dedicate SSID for VPN and SSID for regular ISP using OpenVPN](/RMerl/asuswrt-merlin.ng/wiki/How-to-setup-SSID-for-VPN-and-SSID-for-Regular-ISP-using-OpenVPN.)
- [How to use ipset to block connections](/RMerl/asuswrt-merlin.ng/wiki/Using-ipset)
- [Link Aggregation setup](/RMerl/asuswrt-merlin.ng/wiki/Link-Aggregation)
- [Access modem Web UI on WAN port (no script)](/RMerl/asuswrt-merlin.ng/wiki/Access-modem-Web-UI-on-WAN-port-(no-script))
- [Enforce the use of Google Safesearch on your LAN](/RMerl/asuswrt-merlin.ng/wiki/Enforce-Safesearch)
- [How to have dedicated DHCP options bind to a specific SSID](/RMerl/asuswrt-merlin.ng/wiki/How-to-have-dedicated-DHCP-options-bind-to-a-specific-SSID)
- [How to use Adblock using Pixelserv](https://github.com/RMerl/asuswrt-merlin.ng/wiki/How-to-use-Adblock-using-Pixelserv)
- [How to block scanners, bots, malware, ransomware](https://github.com/RMerl/asuswrt-merlin.ng/wiki/How-to-block-scanners,-bots,-malware,-ransomware)

## Miscellaneous How-Tos and Guides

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

## Reference

- [Credits]
- [Disclaimer]
- [Privacy]
- [Contact]

[About]: ../About-Asuswrt
  "The history of custom firmware by RMerlin and its relationship to ASUS"
[adaptiveQos]: ../Adaptive-QoS-Optimization
[AiMesh]: ../AiMesh
[AMTM]: ../AMTM
[Changes-380]: https://www.asuswrt-merlin.net/changelog-380
  "The original development series, active from 2012 to 2018."
[Changes-386]: https://www.asuswrt-merlin.net/changelog-386
  "An alternative release track for the primary development series; final release November 2024."
[Changes-388]: https://www.asuswrt-merlin.net/changelog
  "The primary development series since November 2017; chances are this is what you want."
[Changes-102]: https://www.asuswrt-merlin.net/changelog-3006
  "Built on top of Asuswrt 5.0 since July 2024; only available for select high-end models."
[cifsMount]: ../Mounting-remote-CIFS-shares
[conntrack]: ../Adjustable-TCPip-connection-tracking
[Contact]: ../Contact
[Credits]: ../Credits
[cronJobs]: ../Scheduled-tasks-(cron-jobs)
[customConfig]: ../Custom-config-files
  "Drop-in files to modify the behavior of system services"
[customDDNS]: ../Custom-DDNS
  "DDNS service not in the pre-defined list? No problem, define it yourself!"
[DDNS]: ../DDNS-services
  "Self-updating domain name resource records for dynamic IP addresses"
[deviceSupport]: ../Supported-Devices
[Disclaimer]: ../Disclaimer
[diskSpindown]: ../Disk-Spindown-when-idle
[dnsCrypt]: ../Secure-DNS-queries-using-DNSCrypt
[dnsDirector]: ../DNS-Director
[dnsPrivacy]: ../DNS-Privacy
[entwareAbout]: https://github.com/Entware/Entware/wiki
[entwareDeluge]: ../Installing-Deluge-through-Entware
[entwareLighttpd]: ../Lighttpd-web-server-with-PHP-support-through-Entware
[entwareMjpg]: https://web.archive.org/web/20230203202759if_/http://www.hqt.ro/webcam-video-surveillance-via-mjpg-streamer-entware/
[entwareRtorrent]: https://github.com/Entware/Entware/wiki/Using-Rtorrent
[entwareSetup]: ../Entware
[entwareTransmission]: ../Installing-Transmission-through-Entware
[entwareTailscale]: ../Installing-Tailscale-through-Entware
[FAQ]: ../FAQ
[Features]: https://www.asuswrt-merlin.net/features
  "A list of all of the added and enhanced functionality in Merlin"
[Installation]: ../Installation
  "Upgrading from stock Asuswrt firmware to Merlin in three easy steps"
[jffsPartition]: ../Jffs
  "Make the most of your device's on-board storage with a new persistent partition"
[nfsExports]: ../NFS-Exports
[openVpnAbout]: ../About-OpenVPN
[openVpnConfiguration]: ../Configuring-OpenVPN
[openVpnKeygen]: ../Generating-OpenVPN-keys-using-Easy-RSA
[openVpnStaticIp]: ../Static-ip-for-OpenVPN-clients
[pbr-380]: ../Policy-based-routing-(manual-method)
[pbr-386]: ../Policy-based-routing
[pbrManual]: ../Policy-based-Port-routing-(manual-method)
[Privacy]: ../Privacy-disclosure
[Reverting]: ../Reverting
  "Restoring your ASUS router to the factory state with stock Asuswrt firmware"
[Screenshots]: https://www.asuswrt-merlin.net/screenshots
  "Example images of the Merlin interface"
[SSH]: ../SSH
  "Real power to manage your router can only be found at the command prompt"
[tlsCertificates]: ../Custom-SSL-certificates
[trafficMonitor]: ../Enhanced-Traffic-monitoring
[userScripts]: ../User-scripts
  "Customize almost any part of Merlin with simple shell scripts"
[vpnDirector]: ../VPN-Director
[wifiRadar]: ../Wi-Fi-Radar
