#
https://github.com/openmiko/openmiko
- https://github.com/anmaped/openfang
- https://github.com/samtap/fang-hacks
- do it: https://github.com/openmiko/openmiko/blob/d4bc71a22556bbbe2f68528b9a0f82dfd4d2fd6e/doc/SXJ02ZM/SXJ02ZM_instructions.md
- buy it: https://www.wyze.com/products/wyze-cam-v2?related_selling_plan=41618559008930&variant=42537265692834
- https://www.reddit.com/r/wyzecam/comments/k0zocr/looks_like_the_v3_is_using_the_ingenic_t31_which/
- https://github.com/openmiko/openmiko/issues/36#issuecomment-945778851 v3
- https://github.com/mrlt8/docker-wyze-bridge#web-ui
```
Hello all. What are the options for the wifi. i cannot figure out how to get WPA2-Personal working and its refusing to connect at all
[12:27](https://openmiko.slack.com/archives/C01B5DQA08G/p1657693657558829)
also why did it make a new account for me lol
white_check_mark
eyes
raised_hands








  [12:33 AM](https://openmiko.slack.com/archives/C01B5DQA08G/p1657693991232889)
https://github.com/openmiko/openmiko/issues/75
[#75 no wifi Wyze Cam V2](https://github.com/openmiko/openmiko/issues/75)
random: Trying to read entropy from /dev/random
Successfully initialized wpa_supplicant
Initializing interface 'wlan0' conf '/etc/wpa_supplicant.conf' driver 'nl80211' ctrl_interface 'N/A' bridge 'N/A'
Configuration file '/etc/wpa_supplicant.conf' -> '/etc/wpa_supplicant.conf'
Reading configuration file '/etc/wpa_supplicant.conf'
Show more
<https://github.com/[openmiko/openmiko](https://github.com/openmiko/openmiko)|openmiko/openmiko>openmiko/openmiko | Jul 13th | Added by [GitHub](https://openmiko.slack.com/services/B020AFF5CTX)



  [7:25 AM](https://openmiko.slack.com/archives/C01B5DQA08G/p1657718729916409)
I think the network card only supports WPA
```
#
https://github.com/EliasKotlyar/Xiaomi-Dafang-Hacks/search?p=2&q=Product+ID+is+not%3A&type=issues
#
https://github.com/EddiG/JVS-H411-repair
#
https://github.com/EliasKotlyar/Xiaomi-Dafang-Hacks/issues/980
#
https://github.com/GrumpyMeow/XiaomiXiaofangFirmware
#
https://github.com/EliasKotlyar/Xiaomi-Dafang-Hacks/blob/master/hacks/howto_modfirmware.md
#
pass
- https://github.com/AMoo-Miki/homebridge-tuya-lan/issues/4
- [    3.491976] RTL871X: rtw_ndev_init(wlan0) if1 mac_addr=00:25:09:8a:1b:9b
# Ingenic XBurst T20 SoC
- Net:   Jz4775-9161
- console=ttyS1,115200n8 mem=39M@0x0 ispmem=8M@0x2700000 rmem=17M@0x2F00000 init=/linuxrc rootfstype=squashfs root=/dev/mtdblock3 rw mtdparts=jz_sfc:256K(boot),5120K(appfs),2560K(kernel),2560K(rootfs),5248K(backup),64K(uid),64K(hwconfig),-(config)
- console=ttyS1,115200n8
- mem=39M@0x0
- init=/linuxrc
- rootfstype=squashfs
- root=/dev/mtdblock3
#
IPC_flash_up.bin
- https://github.com/EliasKotlyar/Xiaomi-Dafang-Hacks/issues/1741#issuecomment-1066129554
# change
`init=/bin/sh`
```
setenv bootargs console=ttyS1,115200n8 root=/dev/mtdblock3 rootfstype=squashfs init=/bin/sh mem=64M memsize=64M
saveenv
```
https://github.com/AMoo-Miki/homebridge-tuya-lan/issues/4#issuecomment-611018113
```
reading IPC_flash_up.bin
11075648 bytes read in 673 ms (15.7 MiB/s)

Product ID :jz_
Product TYPE :
Product VERSION :Z�l�
Update information :30

Can't update the system,Product ID is not: "IPC"!!!!

gpio_request lable = gpioinit gpio = 49
gpio: pin 49 (gpio 49) value is 1
the manufacturer c8
SF: Detected GD25Q128

--->probe spend 4 ms
```
http://www.jovision-usa.com/jvsh210.html
```
reading IPC_flash_up.bin
7798989 bytes read in 476 ms (15.6 MiB/s)

Product ID :IPC
Product TYPE :ash
Product VERSION :NVS.f
Update information :1

Can't update the system,Product type is not: "H210-01" or "H210-16"!!!!

gpio_request lable = gpioinit gpio = 49
gpio: pin 49 (gpio 49) value is 1
the manufacturer c8
SF: Detected GD25Q128
```
```
[  817.322981] RTL871X: assoc success
j���'help'
isvp_t20# 
Unknown command 'U-Bo�command 'Board:' - try 'help'
isvp_t20# 
Unknown command 'Board:' - try 'help'
isvp_t20# 
Unknown command 'Board:' - try 'help'
isvp_t20# U-Boot 2013.07 (Aug 20 2018 - 21:55:34)
Unknown command 'U-Boot' - try 'help'
isvp_t20# 
Unknown command 'U-Boot' - try 'help'
isvp_t20# o
Unknown command 'o' - try 'help'
isvp_t20# Board: ISVP (Inge 
Unknown command 'Board:' - try 'help'
isvp_t20#  H��~��Ł0800̂�

c�k����j�!��r86720000
�����250000000

-�lk�50000000

pclk  125000000

DDRC_DLP:0000f003

�Board:' - try 'help'
isvp_t20# 
Unknown command 'Board:' - try 'help'
isvp_t20# 
Unknown command 'Board:' - try 'help'
isvp_t20# U-Boot 2013.07 (Aug 20 2018 - 21:55:34)
Unknown command 'U-Boot' - try 'help'
isvp_t20# 
Unknown command 'U-Boot' - try 'help'
isvp_t20# 
Unknown �����'U-Boo|' - �H����+���RU�+�7�'HR* *l�R�e 
Unknown command '�5�����k��k��}�ɂj���k���' - try 'help'
isvp_t20# �5��   ����k��k��}��� j���k��� ���
```
```
MP4--------->Sys_time_checkntp failed!
[  150.011329] RTL871X: assoc success
MP4--------->Sys_time_checkntp failed!
MP4--------->Sys_time_checkntp failed!
[  159.605911] RTL871X: assoc success
MP4--------->Sys_time_checkntp failed!
[  164.481944] RTL871X: assoc success
MP4--------->Sys_time_checkntp failed!
MP4--------->Sys_time_checkntp failed!
[  179.213757] RTL871X: assoc success
MP4--------->Sys_time_checkntp failed!
MP4--------->Sys_time_checkntp failed!
[  184.511167] RTL871X: assoc success
MP4--------->Sys_time_checkntp failed!
Video--------->HardWare Trun to NightMode...
--------->ST_ISP_ANTIFLICKER_DISABLE
MP4--------->Sys_time_checkntp failed!
MP4--------->Sys_time_checkntp failed!
MP4--------->Sys_time_checkntp failed!
[  204.801110] RTL871X: assoc success
MP4--------->Sys_time_checkntp failed!
[  210.105266] RTL871X: assoc success
MP4--------->Sys_time_checkntp failed!
MP4--------->Sys_time_checkntp failed!
MP4--------->Sys_time_checkntp failed!
Video--------->HardWare Trun to DayModess...
MP4--------->Sys_time_checkntp failed!
Video--------->powertype---ST_ISP_ANTIFLICKER_50HZ
--------->ST_ISP_ANTIFLICKER_50HZ

U-Boot SPL 2013.07 (Aug 20 2018 - 21:55:34)
pll_init:365

l2cache_clk = 375000000

pll_cfg.pdiv = 8, pll_cfg.h2div = 4, pll_cfg.h0div = 4, pll_cfg.cdiv = 1, pll_cfg.l2div = 3

nf=36 nr = 1 od0 = 1 od1 = 1

cppcr is 02404900

CPM_CPAPCR 0470890d

nf=42 nr = 1 od0 = 1 od1 = 1

cppcr is 02a04900

CPM_CPMPCR 07d0c90d

nf=50 nr = 1 od0 = 1 od1 = 1

cppcr is 03204900

CPM_CPVPCR 0320490d

cppcr 0x9a794410

apll_freq 860160000 

mpll_freq 1000000000 

vpll_freq = 1200000000

ddr sel mpll, cpu sel apll

ddrfreq 500000000

cclk  860160000

l2clk 286720000

h0clk 250000000

h2clk 250000000

pclk  125000000

DDRC_DLP:0000f003



U-Boot 2013.07 (Aug 20 2018 - 21:55:34)

Board: ISVP (Ingenic XBurst T20 SoC)
DRAM:  64 MiB
Top of RAM usable for U-Boot at: 84000000
Reserving 442k for U-Boot at: 83f90000
Reserving 32784k for malloc() at: 81f8c000
Reserving 32 Bytes for Board Info at: 81f8bfe0
Reserving 124 Bytes for Global Data at: 81f8bf64
Reserving 128k for boot params() at: 81f6bf64
Stack Pointer at: 81f6bf48
Now running in RAM - U-Boot at: 83f90000
MMC:   msc: 0
the manufacturer c8
SF: Detected GD25Q128

In:    serial
Out:   serial
Err:   serial
Net:   Jz4775-9161
Hit any key to stop autoboot:  1  0 
gpio_request lable = gpioinit gpio = 49
gpio: pin 49 (gpio 49) value is 1
gpio_request lable = gpioinit gpio = 61
gpio: pin 61 (gpio 61) value is 0
Input:cutinit 81 82
gpio_request lable = cutinit_a gpio = 81
gpio_request lable = cutinit_b gpio = 82
cut check --- ON!
cut check --- OFF!
gpio_request lable = gpioinit gpio = 49
gpio: pin 49 (gpio 49) value is 0
reading IPC_flash_up.bin
** Unable to read file IPC_flash_up.bin **
Can not find update file:IPC_flash_up.bin
gpio_request lable = gpioinit gpio = 49
gpio: pin 49 (gpio 49) value is 1
the manufacturer c8
SF: Detected GD25Q128

--->probe spend 4 ms
SF: 2621440 bytes @ 0x540000 Read: OK
--->read spend 381 ms
## Booting kernel from Legacy Image at 80600000 ...
   Image Name:   Linux-3.10.14
   Image Type:   MIPS Linux Kernel Image (lzma compressed)
   Data Size:    1703946 Bytes = 1.6 MiB
   Load Address: 80010000
   Entry Point:  803b12c0
   Verifying Checksum ... OK
   Uncompressing Kernel Image ... OK

Starting kernel ...

[    0.000000] Initializing cgroup subsys cpu
[    0.000000] Initializing cgroup subsys cpuacct
[    0.000000] Linux version 3.10.14 (root@qinlinux-pc) (gcc version 4.7.2 (Ingenic r2.3.3 2016.12) ) #3 PREEMPT Fri Aug 24 17:15:49 CST 2018
[    0.000000] bootconsole [early0] enabled
[    0.000000] CPU0 RESET ERROR PC:51D474AB
[    0.000000] CPU0 revision is: 00d00101 (Ingenic Xburst)
[    0.000000] FPU revision is: 00b70000
[    0.000000] CCLK:860MHz L2CLK:430Mhz H0CLK:200MHz H2CLK:200Mhz PCLK:100Mhz
[    0.000000] Determined physical RAM map:
[    0.000000]  memory: 004d1000 @ 00010000 (usable)
[    0.000000]  memory: 0002f000 @ 004e1000 (usable after init)
[    0.000000] User-defined physical RAM map:
[    0.000000]  memory: 02700000 @ 00000000 (usable)
[    0.000000] Zone ranges:
[    0.000000]   Normal   [mem 0x00000000-0x026fffff]
[    0.000000] Movable zone start for each node
[    0.000000] Early memory node ranges
[    0.000000]   node   0: [mem 0x00000000-0x026fffff]
[    0.000000] Primary instruction cache 32kB, 8-way, VIPT, linesize 32 bytes.
[    0.000000] Primary data cache 32kB, 8-way, VIPT, no aliases, linesize 32 bytes
[    0.000000] pls check processor_id[0x00d00101],sc_jz not support!
[    0.000000] MIPS secondary cache 128kB, 8-way, linesize 32 bytes.
[    0.000000] Built 1 zonelists in Zone order, mobility grouping off.  Total pages: 9906
[    0.000000] Kernel command line: console=ttyS1,115200n8 mem=39M@0x0 ispmem=8M@0x2700000 rmem=17M@0x2F00000 init=/linuxrc rootfstype=squashfs root=/dev/mtdblock3 rw mtdparts=jz_sfc:256K(boot),5120K(appfs),2560K(kernel),2560K(rootfs),5248K(backup),64K(uid),64K(hwconfig),-(config)
[    0.000000] PID hash table entries: 256 (order: -2, 1024 bytes)
[    0.000000] Dentry cache hash table entries: 8192 (order: 3, 32768 bytes)
[    0.000000] Inode-cache hash table entries: 4096 (order: 2, 16384 bytes)
[    0.000000] Memory: 33748k/39936k available (3751k kernel code, 6188k reserved, 1178k data, 188k init, 0k highmem)
[    0.000000] SLUB: HWalign=32, Order=0-3, MinObjects=0, CPUs=1, Nodes=1
[    0.000000] Preemptible hierarchical RCU implementation.
[    0.000000] NR_IRQS:418
[    0.000000] clockevents_config_and_register success.
[    0.000024] Calibrating delay loop... 858.52 BogoMIPS (lpj=4292608)
[    0.087751] pid_max: default: 32768 minimum: 301
[    0.092737] Mount-cache hash table entries: 512
[    0.097848] Initializing cgroup subsys debug
[    0.102111] Initializing cgroup subsys freezer
[    0.109160] regulator-dummy: no parameters
[    0.113411] NET: Registered protocol family 16
[    0.134544] bio: create slab <bio-0> at 0
[    0.140952] jz-dma jz-dma: JZ SoC DMA initialized
[    0.146085] usbcore: registered new interface driver usbfs
[    0.151627] usbcore: registered new interface driver hub
[    0.157114] usbcore: registered new device driver usb
[    0.162362] i2c-gpio i2c-gpio.1: using pins 57 (SDA) and 58 (SCL)
[    0.168620]  (null): set:249  hold:250 dev=100000000 h=500 l=500
[    0.174732] media: Linux media interface: v0.10
[    0.179309] Linux video capture interface: v2.00
[    0.186104] Switching to clocksource jz_clocksource
[    0.191663] jz-dwc2 jz-dwc2: cgu clk gate get error
[    0.196654] cfg80211: Calling CRDA to update world regulatory domain
[    0.203108] DWC IN DEVICE ONLY MODE
[    0.357026] sft id =========================off
[    0.361644] dwc2 dwc2: Keep PHY ON
[    0.365014] dwc2 dwc2: Using Buffer DMA mode
[    0.569192] dwc2 dwc2: Core Release: 3.00a
[    0.573588] dwc2 dwc2: enter dwc2_gadget_plug_change:2589: plugin = 1 pullup_on = 0 suspend = 0
[    0.582576] NET: Registered protocol family 2
[    0.587514] TCP established hash table entries: 512 (order: 0, 4096 bytes)
[    0.594490] TCP bind hash table entries: 512 (order: -1, 2048 bytes)
[    0.600874] TCP: Hash tables configured (established 512 bind 512)
[    0.607205] TCP: reno registered
[    0.610406] UDP hash table entries: 256 (order: 0, 4096 bytes)
[    0.616358] UDP-Lite hash table entries: 256 (order: 0, 4096 bytes)
[    0.622978] NET: Registered protocol family 1
[    0.627667] RPC: Registered named UNIX socket transport module.
[    0.633679] RPC: Registered udp transport module.
[    0.638370] RPC: Registered tcp transport module.
[    0.643153] RPC: Registered tcp NFSv4.1 backchannel transport module.
[    0.650149] freq_udelay_jiffys[0].max_num = 10
[    0.654622] cpufreq 	udelay 	loops_per_jiffy	
[    0.658994] 12000	 59885	 59885	
[    0.662274] 24000	 119771	 119771	
[    0.665703] 60000	 299428	 299428	
[    0.669146] 120000	 598857	 598857	
[    0.672730] 200000	 998095	 998095	
[    0.676210] 300000	 1497142	 1497142	
[    0.679918] 600000	 2994285	 2994285	
[    0.683644] 792000	 3952457	 3952457	
[    0.687335] 1008000	 5030400	 5030400	
[    0.691144] 1200000	 5988571	 5988571	
[    0.700470] squashfs: version 4.0 (2009/01/31) Phillip Lougher
[    0.707403] jffs2: version 2.2. © 2001-2006 Red Hat, Inc.
[    0.713396] msgmni has been set to 65
[    0.718464] io scheduler noop registered
[    0.722509] io scheduler cfq registered (default)
[    0.728958] jz-uart.1: ttyS1 at MMIO 0x10031000 (irq = 58) is a uart1
[    0.737247] console [ttyS1] enabled, bootconsole disabled
[    0.737247] console [ttyS1] enabled, bootconsole disabled
[    0.752662] brd: module loaded
[    0.757912] loop: module loaded
[    0.761957] zram: Created 2 device(s) ...
[    0.766209] logger: created 256K log 'log_main'
[    0.771634] jz SADC driver registeres over!
[    0.777013] jz TCU driver register completed
[    0.781966] the id code = c84018, the flash name is GD25Q127C
[    0.787927] JZ SFC Controller for SFC channel 0 driver register
[    0.794143] 8 cmdlinepart partitions found on MTD device jz_sfc
[    0.800281] Creating 8 MTD partitions on "jz_sfc":
[    0.805272] 0x000000000000-0x000000040000 : "boot"
[    0.810819] 0x000000040000-0x000000540000 : "appfs"
[    0.816455] 0x000000540000-0x0000007c0000 : "kernel"
[    0.822185] 0x0000007c0000-0x000000a40000 : "rootfs"
[    0.827860] 0x000000a40000-0x000000f60000 : "backup"
[    0.833633] 0x000000f60000-0x000000f70000 : "uid"
[    0.839053] 0x000000f70000-0x000000f80000 : "hwconfig"
[    0.844999] 0x000000f80000-0x000001000000 : "config"
[    0.850680] SPI NOR MTD LOAD OK
[    0.854057] tun: Universal TUN/TAP device driver, 1.6
[    0.859290] tun: (C) 1999-2004 Max Krasnyansky <maxk@qualcomm.com>
[    0.865840] Bus Mode Reg after reset: 0x00020101, cnt=0
[    0.872283] Bus Mode Reg after reset: 0x00020101, cnt=1
[    0.878696] Bus Mode Reg after reset: 0x00020101, cnt=2
[    0.885123] Bus Mode Reg after reset: 0x00020101, cnt=3
[    0.891547] Bus Mode Reg after reset: 0x00020101, cnt=4
[    0.897958] Bus Mode Reg after reset: 0x00020101, cnt=5
[    0.904380] Bus Mode Reg after reset: 0x00020101, cnt=6
[    0.910791] Bus Mode Reg after reset: 0x00020101, cnt=7
[    0.917214] Bus Mode Reg after reset: 0x00020101, cnt=8
[    0.923638] Bus Mode Reg after reset: 0x00020101, cnt=9
[    0.930049] func:jz_mii_bus_probe, synopGMAC_reset failed
[    0.935667] jz_mii_bus: probe of jz_mii_bus.0 failed with error -1
[    0.942155] =======>gmacdev = 0x81a06880<================
[    0.947751] =========>gmacdev->MacBase = 0xb34b0000 DmaBase = 0xb34b1000
[    0.954714] Bus Mode Reg after reset: 0x00020101, cnt=0
[    0.961139] Bus Mode Reg after reset: 0x00020101, cnt=1
[    0.967549] Bus Mode Reg after reset: 0x00020101, cnt=2
[    0.973973] Bus Mode Reg after reset: 0x00020101, cnt=3
[    0.980385] Bus Mode Reg after reset: 0x00020101, cnt=4
[    0.986808] Bus Mode Reg after reset: 0x00020101, cnt=5
[    0.993232] Bus Mode Reg after reset: 0x00020101, cnt=6
[    0.999645] Bus Mode Reg after reset: 0x00020101, cnt=7
[    1.006074] Bus Mode Reg after reset: 0x00020101, cnt=8
[    1.012497] Bus Mode Reg after reset: 0x00020101, cnt=9
[    1.018907] func:jz_mac_probe, synopGMAC_reset failed
[    1.024157] jz_mac: probe of jz_mac.0 failed with error -1
[    1.029946] usbcore: registered new interface driver zd1201
[    1.035877] g_ether gadget: using random self ethernet address
[    1.041982] g_ether gadget: using random host ethernet address
[    1.048448] usb0: MAC c6:a5:df:46:34:d3
[    1.052473] usb0: HOST MAC 96:f6:9f:fd:78:be
[    1.057007] g_ether gadget: Ethernet Gadget, version: Memorial Day 2008
[    1.063896] g_ether gadget: g_ether ready
[    1.068430] wait stable.[246][cgu_msc0]
[    1.072473] jzmmc_v1.2 jzmmc_v1.2.0: vmmc regulator missing
[    1.081033] jzmmc_v1.2 jzmmc_v1.2.0: card inserted, state=0
[    1.111034] jzmmc_v1.2 jzmmc_v1.2.0: register success!
[    1.116416] jzmmc_v1.2 jzmmc_v1.2.1: vmmc regulator missing
[    1.161131] jzmmc_v1.2 jzmmc_v1.2.1: register success!
[    1.166821] TCP: cubic registered
[    1.170261] NET: Registered protocol family 17
[    1.177013] input: gpio-keys as /devices/platform/gpio-keys/input/input0
[    1.184255] drivers/rtc/hctosys.c: unable to open rtc device (rtc0)
[    1.196276] VFS: Mounted root (squashfs filesystem) readonly on device 31:3.
[    1.204054] Freeing unused kernel memory: 188K (804e1000 - 80510000)
mdev is ok......
WORK
/dev/mtdblock1

            _ _ _ _ _ _ _ _ _ _ _ _
            \  _  _   _  _ _ ___
            / /__/ \ |_/
           / __   /  -  _ ___
          / /  / /  / /
  _ _ _ _/ /  /  \_/  \_ ______
___________\___\__________________


hello world
/dev/mtdblock7
these is startup.sh1 
[    2.176914] wait stable.[246][cgu_msc0]
[    2.191135] mmc0: new high speed SDHC card at address e624
[    2.205295] mmcblk0: mmc0:e624 SU08G 7.40 GiB 
[    2.217059]  mmcblk0: p1
[    2.241483] register all isp device successfully!
[    2.258296] @@@@ tx-isp-probe ok @@@@@
[    2.322578] jz_codec_register: probe() successful!
[    2.671467] dma dma0chan24: Channel 24 have been requested.(phy id 7,type 0x06 desc a0880000)
[    2.680755] dma dma0chan25: Channel 25 have been requested.(phy id 6,type 0x06 desc a086f000)
[    2.704874] insmod ok...

[    2.714178] motor_probe730
[    3.095959] RTL871X: module init start
[    3.099857] RTL871X: rtl8189fs v4.3.24.5_19847.20161102_modify_by_Di3_for_airlink
[    3.110044] RTL871X: build time: Jun 11 2018 14:20:45
[    3.115374] wlan power on
[    3.131475] RTL871X: module init ret=0
[    3.190238] mmc1: new SDIO card at address 0001
[    3.212257] RTL871X: HW EFUSE
[    3.222212] RTL871X: efuse file:/home/wifi/8189fs.map, 0x200 byte content read
[    3.229716] RTL871X: EFUSE FILE
[    3.255858] RTL871X: hal_com_config_channel_plan chplan:0x20
[    3.453217] RTL871X: rtw_regsty_chk_target_tx_power_valid return _FALSE for band:0, path:0, rs:0, t:-1
[    3.481972] RTL871X: rtw_ndev_init(wlan0) if1 mac_addr=00:25:09:8a:1b:9b
[    3.775341] FAT-fs (mmcblk0p1): Volume was not properly unmounted. Some data may be corrupt. Please run fsck.


Ingenic-uc1_1 login: >>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>SYS LOG test
FILE:/smbshare/svn/T20_dana_new/sdk/main/main.cpp   FUNC:TXlog_init   LINE:1814
LOG:linux is a good system!
FILE:/smbshare/svn/T20_dana_new/sdk/main/main.cpp   FUNC:TXlog_init   LINE:1815
LOG:I love it
Sys--------->Don't have newest hwconfig file!
Sys--------->Have find HW_CONFIG:/etc/conf.d/fixed/hwconfig.cfg!
system: echo -n 2.2.0320 | md5sum
[    4.758084] gpio:jz->reg = 0xb0010100
[    4.761988] gpio pin: 0x1
[    4.764700] jz->dev_map[0]: 0xcff9efff
[    4.768592] CPU: 0 PID: 139 Comm: sctrl Tainted: G           O 3.10.14 #3
[    4.775666] Stack : 00000006 8003b6c0 00000000 80520000 00000000 00000000 00000000 00000000
	  00000000 00000000 80522e2a 0000003d 81efea58 c01ca2d8 00000000 00000000
	  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000
	  00000000 00000000 00000000 00000000 00000000 81e7fd00 81e7fd84 8045c9d8
	  804b81c7 8003cb24 81e7fe78 8045c9d8 00000000 0000008b 81efea58 81e7fcf8
	  ...
[    4.812797] Call Trace:
[    4.815342] [<80020ca4>] show_stack+0x48/0x70
[    4.819905] [<803b4bdc>] dump_stack+0x20/0x2c
[    4.824457] [<80018b4c>] jz_gpio_request+0xac/0x128
[    4.829519] [<801dbecc>] gpiod_request+0x120/0x220
[    4.834511] [<c01ca1c8>] gpio_ioctl+0x1b0/0x1e8 [st_io]
[    4.839938] [<800e7b5c>] vfs_ioctl+0x2c/0x4c
[    4.844375] 
[    4.845920] arch/mips/xburst/soc-t20/common/gpio.c:gpio functions has redefinitionrequest success! 
[    4.855357] request success! 
[    4.858447] request success! 
[    4.861566] request success! 
[    4.864655] ------------[ cut here ]------------
[    4.869450] WARNING: at drivers/gpio/gpiolib.c:160 gpio_ensure_requested+0x84/0xf0()
[    4.877476] autorequest GPIO-49
[    4.880727] Modules linked in: 8189fs(O) sample_motor(O) st_io(O) audio(O) sinfo(O) sensor_sc2235(O) tx_isp(O)
[    4.891139] CPU: 0 PID: 139 Comm: sctrl Tainted: G           O 3.10.14 #3
[    4.898172] Stack : 00000006 8003b6c0 00000000 00000000 00000000 00000000 00000000 00000000
	  00000000 00000000 80522e2a 0000003d 81efea58 004a0000 00000000 00000000
	  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000
	  00000000 00000000 00000000 00000000 00000000 81e7fd00 81e7fd44 8045c9d8
	  804b81c7 8003cb24 00000000 8045c9d8 00000000 0000008b 81efea58 81e7fcb8
	  ...
[    4.935115] Call Trace:
[    4.937652] [<80020ca4>] show_stack+0x48/0x70
[    4.942171] [<803b4bdc>] dump_stack+0x20/0x2c
[    4.946695] [<80038bcc>] warn_slowpath_common+0x78/0xa8
[    4.952117] [<80038c84>] warn_slowpath_fmt+0x2c/0x38
[    4.957268] [<801dc074>] gpio_ensure_requested+0x84/0xf0
[    4.962779] [<801dc3d8>] gpiod_direction_output+0xc0/0x2e8
[    4.968472] [<c01ca180>] gpio_ioctl+0x168/0x1e8 [st_io]
[    4.973895] [<800e7b5c>] vfs_ioctl+0x2c/0x4c
[    4.978317] 
[    4.979859] ---[ end trace a7c0da81016edf2e ]---
[    4.984729] ------------[ cut here ]------------
[    4.989525] WARNING: at drivers/gpio/gpiolib.c:160 gpio_ensure_requested+0x84/0xf0()
[    4.997547] autorequest GPIO-50
[    5.000796] Modules linked in: 8189fs(O) sample_motor(O) st_io(O) audio(O) sinfo(O) sensor_sc2235(O) tx_isp(O)
[    5.011201] CPU: 0 PID: 139 Comm: sctrl Tainted: G        W  O 3.10.14 #3
[    5.018233] Stack : 00000006 8003b6c0 00000000 00000000 00000000 00000000 00000000 00000000
	  00000000 00000000 80522e2a 0000003d 81efea58 004a0000 00000000 00000000
	  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000
	  00000000 00000000 00000000 00000000 00000000 81e7fd00 81e7fd44 8045c9d8
	  804b81c7 8003cb24 00000000 8045c9d8 00000000 0000008b 81efea58 81e7fcb8
	  ...
[    5.055168] Call Trace:
[    5.057703] [<80020ca4>] show_stack+0x48/0x70
[    5.062221] [<803b4bdc>] dump_stack+0x20/0x2c
[    5.066744] [<80038bcc>] warn_slowpath_common+0x78/0xa8
[    5.072163] [<80038c84>] warn_slowpath_fmt+0x2c/0x38
[    5.077311] [<801dc074>] gpio_ensure_requested+0x84/0xf0
[    5.082822] [<801dc3d8>] gpiod_direction_output+0xc0/0x2e8
[    5.088513] [<c01ca180>] gpio_ioctl+0x168/0x1e8 [st_io]
[    5.093936] [<800e7b5c>] vfs_ioctl+0x2c/0x4c
[    5.098357] 
[    5.099899] ---[ end trace a7c0da81016edf2f ]---
[    5.104772] ------------[ cut here ]------------
[    5.109569] WARNING: at drivers/gpio/gpiolib.c:160 gpio_ensure_requested+0x84/0xf0()
[    5.117591] autorequest GPIO-72
[    5.120841] Modules linked in: 8189fs(O) sample_motor(O) st_io(O) audio(O) sinfo(O) sensor_sc2235(O) tx_isp(O)
[    5.131256] CPU: 0 PID: 139 Comm: sctrl Tainted: G        W  O 3.10.14 #3
[    5.138289] Stack : 00000006 8003b6c0 00000000 00000000 00000000 00000000 00000000 00000000
	  00000000 00000000 80522e2a 0000003d 81efea58 004a0000 00000000 00000000
	  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000
	  00000000 00000000 00000000 00000000 00000000 81e7fd00 81e7fd44 8045c9d8
	  804b81c7 8003cb24 00000000 8045c9d8 00000000 0000008b 81efea58 81e7fcb8
	  ...
[    5.175238] Call Trace:
[    5.177777] [<80020ca4>] show_stack+0x48/0x70
[    5.182295] [<803b4bdc>] dump_stack+0x20/0x2c
[    5.186814] [<80038bcc>] warn_slowpath_common+0x78/0xa8
[    5.192233] [<80038c84>] warn_slowpath_fmt+0x2c/0x38
[    5.197385] [<801dc074>] gpio_ensure_requested+0x84/0xf0
[    5.202894] [<801dc3d8>] gpiod_direction_output+0xc0/0x2e8
[    5.208586] [<c01ca180>] gpio_ioctl+0x168/0x1e8 [st_io]
[    5.214007] [<800e7b5c>] vfs_ioctl+0x2c/0x4c
[    5.218427] 
[    5.219968] ---[ end trace a7c0da81016edf30 ]---
[    5.224834] ------------[ cut here ]------------
[    5.229629] WARNING: at drivers/gpio/gpiolib.c:160 gpio_ensure_requested+0x84/0xf0()
[    5.237653] autorequest GPIO-60
[    5.240905] Modules linked in: 8189fs(O) sample_motor(O) st_io(O) audio(O) sinfo(O) sensor_sc2235(O) tx_isp(O)
[    5.251311] CPU: 0 PID: 139 Comm: sctrl Tainted: G        W  O 3.10.14 #3
[    5.258343] Stack : 00000006 8003b6c0 00000000 00000000 00000000 00000000 00000000 00000000
	  00000000 00000000 80522e2a 0000003d 81efea58 004a0000 00000000 00000000
	  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000
	  00000000 00000000 00000000 00000000 00000000 81e7fd00 81e7fd44 8045c9d8
	  804b81c7 8003cb24 00000000 8045c9d8 00000000 0000008b 81efea58 81e7fcb8
	  ...
[    5.295284] Call Trace:
[    5.297821] [<80020ca4>] show_stack+0x48/0x70
[    5.302339] [<803b4bdc>] dump_stack+0x20/0x2c
[    5.306857] [<80038bcc>] warn_slowpath_common+0x78/0xa8
[    5.312279] [<80038c84>] warn_slowpath_fmt+0x2c/0x38
[    5.317428] [<801dc074>] gpio_ensure_requested+0x84/0xf0
[    5.322937] [<801dc15c>] gpiod_direction_input+0x7c/0x218
[    5.328539] [<c01ca1e0>] gpio_ioctl+0x1c8/0x1e8 [st_io]
[    5.333959] [<800e7b5c>] vfs_ioctl+0x2c/0x4c
[    5.338381] 
[    5.339923] ---[ end trace a7c0da81016edf31 ]---
::::::TF pressed
>>>>>>>>>>>>>>>>>>>>>>>>>>>>>eth check!
system: ifconfig -a
Eth--------->find netcat failed! line:241
Eth--------->Method3:find eth card failed! line:359
Main--------->eth_netcard_init failed!
[    5.851013] codec_set_device: set device: MIC...
set safe_suppression_value 1.500000 
AI--------->start success!
aecMode = 0
dtdEnable = 1
dtdBandNum = 4
dtdPowThd = 6000000.000000
dtdDxRatio = 0.100000
safeSupression = 1.500000
[    7.291022] codec_set_device: set device: speaker...
AO--------->VOL :70
AO--------->Gain:30
AO--------->start success!
>>>>>>>>>>>>>>>>>>>>>>>>>>>>> [product]:SXC_C201
>>>>>>>>>>>>>>>>>>>>>>>>>>>>> [version]:V2.2.0320
>>>>>>>>>>>>>>>>>>>>>>>>>>>>> [ sensor]:SENSOR_SC2235
********
********
********
********
********
********
********
********
********
********
[    7.897629] request success! 
[    7.900878] request success! 
[    7.904007] request success! 
[    7.907101] ------------[ cut here ]------------
[    7.911899] WARNING: at drivers/gpio/gpiolib.c:160 gpio_ensure_requested+0x84/0xf0()
[    7.919924] autorequest GPIO-81
[    7.923176] Modules linked in: 8189fs(O) sample_motor(O) st_io(O) audio(O) sinfo(O) sensor_sc2235(O) tx_isp(O)
[    7.933586] CPU: 0 PID: 139 Comm: sctrl Tainted: G        W  O 3.10.14 #3
[    7.940620] Stack : 00000006 8003b6c0 00000000 00000000 00000000 00000000 00000000 00000000
	  00000000 00000000 80522e2a 0000003d 81efea58 004a0000 00000000 00000000
	  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000
	  00000000 00000000 00000000 00000000 00000000 81e7fd00 81e7fd44 8045c9d8
	  804b81c7 8003cb24 00000000 8045c9d8 00000000 0000008b 81efea58 81e7fcb8
	  ...
[    7.977560] Call Trace:
[    7.980101] [<80020ca4>] show_stack+0x48/0x70
[    7.984621] [<803b4bdc>] dump_stack+0x20/0x2c
[    7.989143] [<80038bcc>] warn_slowpath_common+0x78/0xa8
[    7.994565] [<80038c84>] warn_slowpath_fmt+0x2c/0x38
[    7.999713] [<801dc074>] gpio_ensure_requested+0x84/0xf0
[    8.005223] [<801dc3d8>] gpiod_direction_output+0xc0/0x2e8
[    8.010917] [<c01ca180>] gpio_ioctl+0x168/0x1e8 [st_io]
[    8.016339] [<800e7b5c>] vfs_ioctl+0x2c/0x4c
[    8.020763] 
[    8.022307] ---[ end trace a7c0da81016edf32 ]---
[    8.031161] ------------[ cut here ]------------
[    8.035975] WARNING: at drivers/gpio/gpiolib.c:160 gpio_ensure_requested+0x84/0xf0()
[    8.043998] autorequest GPIO-82
[    8.047249] Modules linked in: 8189fs(O) sample_motor(O) st_io(O) audio(O) sinfo(O) sensor_sc2235(O) tx_isp(O)
[    8.057663] CPU: 0 PID: 139 Comm: sctrl Tainted: G        W  O 3.10.14 #3
[    8.064695] Stack : 00000006 8003b6c0 00000000 00000000 00000000 00000000 00000000 00000000
	  00000000 00000000 80522e2a 0000003d 81efea58 004a0000 00000000 00000000
	  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000
	  00000000 00000000 00000000 00000000 00000000 81e7fd00 81e7fd44 8045c9d8
	  804b81c7 8003cb24 00000000 8045c9d8 00000000 0000008b 81efea58 81e7fcb8
	  ...
[    8.101633] Call Trace:
[    8.104173] [<80020ca4>] show_stack+0x48/0x70
[    8.108695] [<803b4bdc>] dump_stack+0x20/0x2c
[    8.113218] [<80038bcc>] warn_slowpath_common+0x78/0xa8
[    8.118640] [<80038c84>] warn_slowpath_fmt+0x2c/0x38
[    8.123789] [<801dc074>] gpio_ensure_requested+0x84/0xf0
[    8.129299] [<801dc3d8>] gpiod_direction_output+0xc0/0x2e8
[    8.134995] [<c01ca180>] gpio_ioctl+0x168/0x1e8 [st_io]
[    8.140421] [<800e7b5c>] vfs_ioctl+0x2c/0x4c
[    8.144840] 
[    8.146383] ---[ end trace a7c0da81016edf33 ]---
[    8.154070] ------------[ cut here ]------------
[    8.158882] WARNING: at drivers/gpio/gpiolib.c:160 gpio_ensure_requested+0x84/0xf0()
[    8.166907] autorequest GPIO-61
[    8.170156] Modules linked in: 8189fs(O) sample_motor(O) st_io(O) audio(O) sinfo(O) sensor_sc2235(O) tx_isp(O)
[    8.180568] CPU: 0 PID: 139 Comm: sctrl Tainted: G        W  O 3.10.14 #3
[    8.187602] Stack : 00000006 8003b6c0 00000000 00000000 00000000 00000000 00000000 00000000
	  00000000 00000000 80522e2a 0000003d 81efea58 004a0000 00000000 00000000
	  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000
	  00000000 00000000 00000000 00000000 00000000 81e7fd00 81e7fd44 8045c9d8
	  804b81c7 8003cb24 00000000 8045c9d8 00000000 0000008b 81efea58 81e7fcb8
	  ...
[    8.224542] Call Trace:
[    8.227078] [<80020ca4>] show_stack+0x48/0x70
[    8.231600] [<803b4bdc>] dump_stack+0x20/0x2c
[    8.236121] [<80038bcc>] warn_slowpath_common+0x78/0xa8
[    8.241539] [<80038c84>] warn_slowpath_fmt+0x2c/0x38
[    8.246688] [<801dc074>] gpio_ensure_requested+0x84/0xf0
[    8.252198] [<801dc3d8>] gpiod_direction_output+0xc0/0x2e8
[    8.257890] [<c01ca180>] gpio_ioctl+0x168/0x1e8 [st_io]
[    8.263314] [<800e7b5c>] vfs_ioctl+0x2c/0x4c
[    8.267736] 
[    8.269278] ---[ end trace a7c0da81016edf34 ]---
Camvideo--------->Begin to start HardWare ircut_check
+++++++++++++++++SYSTEM INIT
SENSOR type:SENSOR_SC2235
+++++++++++++++++SYSTEM INIT
sample_system_init start
[    8.300930] set sensor gpio as PA-high-10bit
[    8.330583] sc2235 0-0030: sc2235 chip found @ 0x30 (i2c0)
[    8.341090] tx_isp: Registered sensor subdevice sc2235 0-0030
[    8.463086] ###### image_tuning_v4l2_open 4329 #######
FPS_num--------->20
FPS_den--------->1
ImpSystemInit success
chn[i].index:0
,chn[i].fs_chn_attr.crop.width:1920
,chn[i].fs_chn_attr.crop.height:1080
,chn[i].fs_chn_attr.picWidth:1920
,chn[i].fs_chn_attr.picHeight:1080
st_common--------->maxGop:30
st_common--------->outBitRate:1024
i264e[info]: profile Main, level 4.0
[    8.507644] &&& chan1  scaler.max_width = 1920 max_height = 1080  min_width = 128 min_height = 128 &&&
[chn0] scaler->outwidth = 0 scaler->outheight = 0, sscaler.outwidth = 0 sscaler.outheight = 0
timeupdate_thread -- start!
w=608  h=64
Storage--------->Mount success!
Main--------->Total size:7572	Free size:65
MP4--------->mp4_record_init...
MP4--------->mp4_multiplayback_init...
MP4--------->record thread create...
MP4--------->Sys_time_checkntp failed!
MP4--------->mp4_record_flush...
Dana--------->Find dana config file:/etc/conf.d/danale.conf
Dana--------->danavideo start
Dana--------->danavideo USING LIBDANAVIDEO_VERSION 1.0.180814
Dana--------->Begin to start dana Air Link...
Get ID:fmt 
ID data length:16
Find data region
PCM data length:21698
Dana--------->Dana server: danaairlink_init succeeded
Video--------->HardWare Trun to NightMode...
[   13.798914] device wlan0 entered promiscuous mode
MP4--------->Sys_time_checkntp failed!
--------->ST_ISP_ANTIFLICKER_DISABLE
Dana--------->Dana server: danaairlink_start_once succeeded
[   16.838512] RTL871X: assoc success
MP4--------->Sys_time_checkntp failed!
[   22.104802] RTL871X: assoc success
MP4--------->Sys_time_checkntp failed!
MP4--------->Sys_time_checkntp failed!
[   31.697675] RTL871X: assoc success
MP4--------->Sys_time_checkntp failed!
[   37.384806] RTL871X: assoc success
MP4--------->Sys_time_checkntp failed!
MP4--------->Sys_time_checkntp failed!
MP4--------->Sys_time_checkntp failed!
[   52.103338] RTL871X: assoc success
MP4--------->Sys_time_checkntp failed!
[   56.949522] RTL871X: assoc success
MP4--------->Sys_time_checkntp failed!
MP4--------->Sys_time_checkntp failed!
Video--------->HardWare Trun to DayModess...
Video--------->powertype---ST_ISP_ANTIFLICKER_50HZ
--------->ST_ISP_ANTIFLICKER_50HZ
```
#
https://www.openipcam.com/