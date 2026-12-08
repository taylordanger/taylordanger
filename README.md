<p align="center">
  <img src="images/terminal-header.svg" alt="taylordanger, aka TheCatwoman: haunted e-paper gadgets, props and tiny OSes" width="900"/>
</p>

I build e-paper gadgets that look like props from a horror movie or an anime: a working copy of the clamshell e-reader from *It Follows*, a GPS that boots to a pixel witch, a bunny that lives on a 1.54" screen. The build logs are on [Hackaday](https://hackaday.io/hacker/1429179-thecatwoman). The code and the boards are here.

```console
$ ls -l ~/bench
shellphone/      dual e-paper clamshell     rev B boards in fab @ PCBWay
starlight-nav/   offline e-paper GPS        hand-wired, witch is awake
esp32-154/       ESP32-S3 + 1.54" board     3 boards coming from PCBWay
virtual-pet/     e-paper bunny              alive. probably hungry.
```

---

## ShellPhone / Neon Grimoire

<img src="images/shellphone.jpg" alt="ShellPhone dual e-paper clamshell" width="380" align="right"/>

A working replica of the clamshell e-reader from *It Follows*: two round halves, two 4.2" e-paper screens and one ESP32-S3, with the second display board wired through the hinge. The reader UI already runs on real e-paper. The first book in its library is *Frankenstein*.

**Status:** Rev B round boards are in fab.

[Build log on Hackaday →](https://hackaday.io/project/204107-a-dual-display-e-paper-device)

<br clear="right"/>

## Starlight Navigator

<img src="images/starlight.jpg" alt="Starlight Navigator e-paper GPS" width="380" align="right"/>

An offline GPS that works like an RPG item. It boots to a pixel witch, the menus live in a Spellbook (map, compass, trip log, waypoints), the labels are in English and Japanese, and a physical key zooms the street map down to the next block.

**Status:** hand-wired prototype on a 4.2" e-paper panel.

[Hackaday →](https://hackaday.io/project/207568-starlight-navigator-gps-epaper-map)

<br clear="right"/>

## ESP32-154

<img src="images/esp32-154.png" alt="ESP32-154 board render" width="380" align="right"/>

My own board for small e-paper builds: ESP32-S3, a 24-pin connector for a 1.54" panel, USB-C, Li-ion charging and four buttons.

**Status:** 3 assembled boards on order from PCBWay. Logs coming soon.

<br clear="right"/>

## ESP32 Virtual Pet

<img src="images/virtual-pet.jpg" alt="ESP32 e-paper virtual pet" width="380" align="right"/>

A Tamagotchi-style bunny on an ESP32 and a 1.54" e-paper screen. It keeps time over Wi-Fi, and it's the build where PCBWay first came on board.

[Hackaday →](https://hackaday.io/project/197970-esp32-epaper-virtual-pet) · [Code →](https://github.com/taylordanger/ESP32-Virtualpet)

<br clear="right"/>

---

### Smaller experiments

- [GxEPD-Multiple-Epaper-Screen-Example](https://github.com/taylordanger/GxEPD-Multiple-Epaper-Screen-Example): running several e-paper screens from one ESP32, the trick behind ShellPhone
- [terminull_b8sed](https://github.com/taylordanger/terminull_b8sed): a terminal text editor in C, with syntax highlighting. Use for evil.
- [tables.c](https://github.com/taylordanger/tables.c): a progress bar where a little guy flips a table (╯°□°)╯︵ ┻━┻
- [OpenWRT-proxmox](https://github.com/taylordanger/OpenWRT-proxmox) and [slackware-proxmox](https://github.com/taylordanger/slackware-proxmox): scripts that install OpenWrt and Slackware VMs on Proxmox

---

<p align="center">
  Custom boards for ShellPhone, the virtual pet and ESP32-154 are sponsored by <a href="https://www.pcbway.com"><b>PCBWay</b></a>.
</p>

**Toolbox:** ESP32 · RP2040 · e-paper · KiCad · C/C++ · Python

**Elsewhere:** [Hackaday](https://hackaday.io/hacker/1429179-thecatwoman) · [LinkedIn](https://linkedin.com/in/taylordanger) · [Email](mailto:lauren.taylor.sheppard@gmail.com)
