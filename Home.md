[**First of all, unlock your bootloader if you haven't done yet.**](https://github.com/GiaSen/device_lenovo_kunlun2/wiki/Bootloader-Unlock)

***

# How to clean flash a new ROM, with OSS vendor
- Use latest [official TWRP](https://twrp.me/lenovo/lenovok10note.html)
- [Check if your device is kunlun2 or kunlun2_row](https://github.com/GiaSen/device_lenovo_kunlun2/wiki/kunlun2-or-kunlun2_row)
- Go to Wipe section and Format Data, then write _yes_ to confirm
- Reboot recovery (to recovery)
- Wipe data, vendor, cache and dalvik
- Flash ROM zip
- Flash [GApps](https://github.com/GiaSen/device_lenovo_kunlun2/wiki/GApps) zip (PE/PE+ ALREADY HAS GAPPS)
- Flash Magisk zip if you want to root
- Reboot and enjoy your custom ROM

# How to clean flash an old ROM, with prebuilt vendor
- Use latest [official TWRP](https://twrp.me/lenovo/lenovok10note.html)
- Go to Wipe section and Format Data, then write _yes_ to confirm
- Reboot recovery (to recovery)
- Wipe data, vendor, cache and dalvik
- Flash [vendor+firmware zip](https://drive.google.com/file/d/1sLWwV_4NQPTVPnMiKuaJzqZ_Gmme-nBM/view?usp=sharing) or [vendor+firmware INDIA_ROW_GPS zip](https://drive.google.com/file/d/1BvJ5TmwNf3FhvXOm5veVYrBKhtSdPrnV/view?usp=sharing) (both are from ZUI 11.5.117)
- Flash ROM zip
- Flash [GApps](https://github.com/GiaSen/device_lenovo_kunlun2/wiki/GApps) zip
- Flash Magisk zip if you want to root
- Reboot and enjoy your custom ROM

## Notes:
* When formatting data you'll lose all your internal storage, data and apps
* Pixel Experience already has Gapps
* You can safely change vendor with dirty flash if your GPS isn't working properly on a version (dirty flash = just flash the zip and reboot)

v3 vendor INDIA/ROW GPS
- Android 9 GPS Stack from 11.0.224 in Android 10 117 vendor v3
*** 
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