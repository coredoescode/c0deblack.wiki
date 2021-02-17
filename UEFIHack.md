Module information:
```
Module-Name: UEFIHack
Module-Repo: https://github.com/coredoescode/UEFIHack
Module-Version: 1.9.4-beta
Module-Author: coredoescode
```
**Note: This module is a modified version of HackBGRT by Metabolix. All credit for this code should go to Metabolix.**

UEFIHack is a custom UEFI application which is copied over the WBM bootia64.efi, bootx86.efi, and bootmgfw.efi in the {ESP}\\EFI\\Microsoft\\Boot folder. This modifies some BGRT information, and injects a bit of custom code into the operating system, then chainloads the main bootmgfw.efi file to start c0deblacked windows. Files are located in {ESP}\\EFI\\blackf8_uefi\\. This code is also used for uefiboot, however with slightly different configuration settings.

Splash file that is written to the BGRT is located in C:\\blackf8\\c0deblack\\Modules\\blackf8_uefi\\splash.bmp.

UEFIHack does support direct-to-image boot, however that functionality is enabled in the uefiboot module.

**Configuration**
The default configuration is as follows:
```
boot=\EFI\blackf8_uefi\bootmgfw-original.efi
image=x=auto,y=auto,path=\EFI\blackf8_uefi\splash.bmp
resolution=-1x-1
debug=1
```

This module does not support configuration changes manually. The only module marked as Allow-ModifyConfig by this module is ml.coresdev.blackf8.blackf8_uefilogochanger (UEFILogoChanger). The configuration for this module will be protected by the c0deblack loader unless UEFILogoChanger calls the RequestConfigModifyPermission() in blackf8.h.