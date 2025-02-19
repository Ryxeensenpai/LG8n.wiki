**Follow the instructions carefully!!!**

**Step 1 :**
- First you must be on **HiOS 12 Firmware with   v2678 version**
- Secondly you must already unlock your bootloader
- After that you must have ADB Fastboot Platform Tools in your Pc/Laptop or bugjaeger on Second phones if you don't have Pc/Laptop
- Download all packages (Rom, Vendor_boot, boot, AB Prep Tools, OrangeFox Recovery(img), vbmeta.img from stock rom)

**Step 2 :**

```bash
PS : If you already doing disable Vbmeta
and flashing AB Prep Tools,
you can skip to Installation OrangeFox
and next Format data and flashing Rom.
```


- Reboot your device to bootloader
- Disable Vbmeta by writing command: 

```
fastboot flash vbmeta --slot all --disable-verity --disable-verification path/to/your/vbmeta.img
```

And then flash OrangFox.img using command:

```
fastboot flash vendor_boot --slot=all /path/to/your/orangefox.img
```


- After that reboot to recovery using command:

```
fastboot reboot recovery
```


- After you're in recovery, go to icon like folder and search your AB Prep Tools and flash
__from this you now done first ever step to flash custom rom__

- Next, go to icon trash cane and select format data, type yes

- After that back to icon folder and search your Rom.zip and flash

- After flashing done, you need to flash orangefox again so after you reboot recovery, you're still on orangefox

*You can use alternative installation like using ADB sideload

**For ADB installation**

- You must download all the packages into laptop/pc/second phones if you use bugjaeger

- Next go to Advance Menu (iron on the bottom right and select ADB Sideload

- In the ADB Fastboot Platform Tools (cmd), write command:

```
adb sideload /path/to/your/Rom.zip
```


*For Bugjaeger users can directly choose ADB Sideloading and select the rom.zip

- Wait until Installation process finish

*If you encounter any pop ups, just select Yes.

- After installation process done, you will see other pop up says whether you want to install new packages by reboot to recovery now or No. 

*If you want to install additional packages like GAPPS (especially for Vanilla Roms) or Custom kernel, select Yes. and if you want to choose reboot system select No and continue select Reboot System.

- Enjoy Your Custom Rom!