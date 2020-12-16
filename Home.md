[**First of all, unlock your bootloader if you haven't done yet.**](https://github.com/GiaSen/device_lenovo_kunlun2/wiki/Bootloader-Unlock)

***

# How to clean flash
- Use latest [official TWRP](https://sourceforge.net/projects/mauronofrio-twrp/files/Kunlun2/twrp-3.4.0-10-kunlun2-mauronofrio.img/download) or OrangeFox or SHRP
- Go to Wipe section and Format Data, then write _yes_ to confirm
- Reboot recovery (to recovery)
- Wipe data, vendor, cache and dalvik
- Flash [vendor+firmware zip](https://drive.google.com/file/d/1sLWwV_4NQPTVPnMiKuaJzqZ_Gmme-nBM/view?usp=sharing) (from ZUI 11.5.117 v3)
- Flash ROM zip
- Flash [GApps](https://github.com/GiaSen/device_lenovo_kunlun2/wiki/GApps) zip
- Flash Magisk zip if you want to root
- Reboot and enjoy your custom ROM

## Notes:
* When formatting data you'll lose all your internal storage, data and apps
* Pixel Experience already has Gapps
 
v3 vendor
- Fixed dark bootanimation on SELinux enforcing builds
***
v2 vendor
- Switched to FBE from FDE encryption method
***

If you are having any issue flashing you can ask for help in our Telegram groups
* [@LenovoK10Note](https://t.me/LenovoK10Note)
* [@Lenovoz6lite](https://t.me/Lenovoz6lite)

Follow our Telegram Channel not to miss latest updates
* [@LenovoK10NoteDownloads](https://t.me/LenovoK10NoteDownloads)