# Hackintosh ASUS ROG STRIX B460I

This repository is about a Hackintosh based on the **Asus ROG STRIX B460I** motherboard.

The Hackintosh is based on OpenCore (1.0.6 at time of writing) and macOS Sequioa 15.8.5 following the [Dortania Guide](https://dortania.github.io/OpenCore-Install-Guide/) for [Comet Lake](https://dortania.github.io/OpenCore-Install-Guide/config.plist/comet-lake.html#starting-point).

The focus of this Hackintosh was looks, functionality and quiet operation rather than performance per Dollar. This has been achieved since there is currently nothing that doesn't work and the fans barely spin at all.

## Hardware

* Case: [Louque Ghost S1](https://www.louqe.com/ghost-s1/)
* Motherboard: [Asus ROG STRIX B460-I](https://www.asus.com/us/Motherboards/ROG-STRIX-B460-I-GAMING/) (BIOS version 1505)
* WiFi module: Broadcom BCM94360NG NGFF M.2. This replaces the intel chip that comes with the Asus board. See [here](https://www.tonymacx86.com/threads/the-everything-works-asus-z390-i-gaming-i7-8700k-sapphire-nitro-radeon-rx-vega-64-build.272572/#DW1560) for instructions on how to do this. The B460 board was chosen because it doesn't have a CNVi wifi module, like the ROG STRIX Z490I board for example, that can't be replaced. You can buy this module on eBay, Aliexpress or Amazon. Only problem is that it seems to only use one spatial stream when cold booted into macOS. See [here](https://github.com/acidanthera/bugtracker/issues/1532). UPDATE: This can be fixed by using [AirportBrcmFixup.kext](https://github.com/acidanthera/AirportBrcmFixup). NOTE: This WiFi card not working out of the box anymore since Sonoma - see below.
* CPU: [Intel Core i5-10600](https://ark.intel.com/content/www/us/en/ark/products/199273/intel-core-i5-10600-processor-12m-cache-up-to-4-80-ghz.html)
* Cooler: [Noctua NH-L12 Ghost S1 Edition](https://noctua.at/en/nh-l12-ghost-s1-edition)
* GPU: Intel UHD630 and [Sapphire Pulse RX 5600 XT BE](https://www.sapphiretech.com/en/consumer/pulse-radeon-rx-5600-xt-be-6g-gddr6). The normal (not BE) edition doesn't fit in the case!
* RAM: [CORSAIR VENGEANCE LPX DDR4 3000 16GB(8G×2)](https://www.corsair.com/uk/en/Categories/Products/Memory/VENGEANCE-LPX/p/CMK16GX4M2B3000C15)
* Storage: [Western Digital SN750 1 TB M.2-2280 NVME](https://www.westerndigital.com/products/internal-drives/wd-black-sn750-nvme-ssd)
* PSU: [Corsair SF 600W 80+ Platinum](https://www.corsair.com/us/en/Categories/Products/Power-Supply-Units/Power-Supply-Units-Advanced/SF-Series/p/CP-9020182-NA)

## Details

### BIOS
There is no CFG-lock issue with this board. Installing BIOS version 0707 (or higher) is worth it as it enables higher resolutions in the boot loader screen for me.

Things I changed from default:
* Fast boot: OFF
* Intel Virtualization Technology: ON
* OS type: Windows UEFI
* Multi Monitor support: ON
* Above 4G decoding: Enabled
* Resizable BAR support: Auto
* Memory Profile: XMP1
* Asus Performance Enhancement: ON
* Clear the platform key as this disables secure boot.

### SSDTs
Compiled by following the [Dortania's ACPI Guide](https://dortania.github.io/Getting-Started-With-ACPI/), the `.dsl` SSDT files can be found in SSDTS folder. You will need [MaciASL](https://github.com/acidanthera/MaciASL) to compile them.

* SSDT-AWAC (enable the legacy RTC clock)
* SSDT-EC-USBX (Fix embedded controller)
* SSDT-PLUG (Power management)
* SSDT-RHUB (reset USB controller)
* SSDT-SBUS-MCHC (SMBus support)
* [SSDT-RX5700XT](https://www.tonymacx86.com/threads/amd-radeon-performance-enhanced-ssdt.296555/) (Better support for RX5600/5700)

### Kexts
Download them from their official repo
* [AppleALC.kext](https://github.com/acidanthera/AppleALC) - Audio
* [IntelMausiEthernet.kext](https://github.com/Mieze/IntelMausiEthernet) - Ethernet. Switched back from [IntelMausi.kext](https://github.com/acidanthera/IntelMausi) as it has received more updates recently.
* [Lilu.kext](https://github.com/acidanthera/Lilu) - Enables various patching
* [NVMeFix.kext](https://github.com/acidanthera/NVMeFix) - Better NVMe support
* [VirtualSMC](https://github.com/acidanthera/VirtualSMC) SMCProcessor.kext, SMCSuperIO.kext, VirtualSMC.kext - SMC emulator
* USB-Map.kext - Available from the kexts folder in this repo. This maps the 6 USB3 ports and the two internal ones used for Bluetooth and the Aura header. See USB section.
* [WhateverGreen.kext](https://github.com/acidanthera/WhateverGreen) - Various graphics related patches
* [XHCI-unsupported.kext](https://github.com/RehabMan/OS-X-USB-Inject-All) - There is a patched version of this in this repo. Needed for USB3 to work.
* [DAGPM.kext](https://www.tonymacx86.com/threads/amd-radeon-performance-enhanced-ssdt.296555/) - Better power management for AMD Navi GPUs.
* [HibernationFixup.kext](https://github.com/acidanthera/HibernationFixup) - Added this back as it seems like my computer crashed when in sleep mode for more than 24h. Need more testing to see if this fixes it though.
* [RestrictEvents.kext](https://github.com/acidanthera/RestrictEvents) - Needed to make OTA updates work on Sequoia.

### USB
This board has two USB controllers. The Intel one that drives the 6 USB3 ports on the rear panel as well as Bluetooth and the Aura header. I'm not using the internal USB ports - so the supplied USB Map will not map these. Currently 14 ports are mapped - so there is room for one more logical port. The second controller is for the rear USB-C port and it doesn't need a USB map.

The front USB ports that I didn't map have the following IDs (thanks to [zhzhzh88](https://www.reddit.com/r/hackintosh/comments/hbcdgq/asus_rog_strix_b460i_gaming_mobo_hackintosh/g8cmw5b?utm_source=share&utm_medium=web2x&context=3)):
* HS01, port 0x01 (USB2)
* HS02, port 0x02 (USB2)
* SS01, port 0x11 (USB3)
* SS02, port 0x12 (USB3)

In addition to the USB-Map.kext you also need the modified XHCI-unsuported.kext to enable USB3 ports. The modification is to add an entry for device id 0xa3af8086. See [here](https://github.com/RehabMan/OS-X-USB-Inject-All/issues/29)

<img src="assets/hackintool-usb.png" width="500" alt="Hackintool USB"/>

### Note on Navi GPU
I found that installing the kext and SSDT from [here](https://www.tonymacx86.com/threads/amd-radeon-performance-enhanced-ssdt.296555/) not only improves Geekbench scores (see below), but also real world performance in Mafia III. Without it the GPU seemed to thermal throttle after a few minutes of playing and the frame rate would drop really low. Interestingly I did not see this happen with [Unigine Heaven](https://benchmark.unigine.com/heaven) which is much harder on the GPU.

### Note on WiFi
I currently live without WiFi in Sequoia as I don't need it. There is a promising project - [SimpleBCM](https://github.com/laobamac/SimpleBCM) - which promises to bring back WiFi without having to disable SIP.

### Config.plist

#### DeviceProperties
Below are the properties that are board specific or deviate from the [Dortania guide](https://dortania.github.io/OpenCore-Install-Guide/config.plist/comet-lake.html)

##### Graphics
PciRoot(0x0)/Pci(0x2,0x0)
 * AAPL,ig-platform-id = 07009B3E
 * framebuffer-patch-enable = 01000000
 * igfxfw = 02000000
 * device-id = 9B3E0000

The device-id is needed, otherwise you will get crashes in Firefox/Safari and probably elsewhere.
igfxfw enables the Apple firmware to be uploaded which improves performance.

##### Audio
PciRoot(0x0)/Pci(0x1F,0x3)
 * layout-id = 0B000000
 
#### Kernel
 Quirks > DisableRtcChecksum = TRUE - This prevents the BIOS from restarting into safe mode
 Quirks > ResizeAppleGpuBars = 0 - Without this the GPU won't work if Resizable BAR support is enabled.
 Misc > Boot > HibernateMode = Auto - Not sure if this is necessary. The machine sleeps fine without this, but maybe this enables deeper hibernation.
 Misc > Security > SecureBootModel = Disabled - Needed to make OTA updates work on Sequoia
 All other settings follow the Dortania guide.
 
#### PlatformInfo
I used the iMac20,1 SMBIOS as per the Dortania guide.

#### NVRAM
7C436110-AB2A-4BBB-A880-FE41995C9F82 > boot-args: Add agdpmod=pikera - This is needed for Navi GPUs to work. Also add revpatch=sbvmm - this is a setting for the RestrictEvents kext that makes OTA updates work.

### Benchmarks

| Item | Score |
|---|---|
| CPU - Geekbench | [Single / Multi-Core](https://browser.geekbench.com/v5/cpu/3795927): 1221 / 6275 |
| Intel UHD630 - Geekbench | [OpenCL](https://browser.geekbench.com/v5/compute/1509911) / [Metal](https://browser.geekbench.com/v5/compute/1509921): 5319 / 4972 |
| RX 5600 XT - Geekbench | [OpenCL](https://browser.geekbench.com/v5/compute/1612224) / [Metal](https://browser.geekbench.com/v5/compute/1612235): 43209 / 45144 |
| RX 5600 XT - Geekbench ([with Radeon performance improvements](https://www.tonymacx86.com/threads/amd-radeon-performance-enhanced-ssdt.296555/)) | [OpenCL](https://browser.geekbench.com/v5/compute/1662816) / [Metal](https://browser.geekbench.com/v5/compute/1662822): 54139 / 61044 |

### Screenshots
<img src="assets/system-overview.png" width="500" alt="System Overview"/>
<img src="assets/hackintool-peripherals.png" width="500" alt="Hackintool Peripherals"/>

### References
* [Dortania Configuration](https://dortania.github.io/docs/latest/Configuration.html)
* [ASUS ROG strix Z490I Hackintosh](https://github.com/jergoo/Hackintosh-ROG-STRIX-Z490I)
* [ASUS ROG strix B460I Manual](https://dlcdnets.asus.com/pub/ASUS/mb/LGA1200/ROG_STRIX_B460-I_GAMING/E16234_ROG_STRIX_B460-I_GAMING_UM_WEB.pdf)
