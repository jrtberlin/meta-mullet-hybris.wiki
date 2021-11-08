| Type | Description |
| --- | --- |
| Product Name | Misfit Vapor |
| Model Name | MIS700X |
| ODM/OEM | Compal |
| Codename | mullet |
| Android Version | 8.0 |
| SoC | msm8909w |
| defconfig | msm8909w-perf_defconfig |
| RAM | 512 MB |
| Storage | 4GB |
| Resolution | 450x450 |


cmd_line=`sched_enable_hmp=0 androidboot.hardware=mullet console=ttyHSL0,115200,n8 androidboot.console=ttyHSL0 msm_rtb.filter=0x237 ehci-hcd.park=3 earlyprintk buildvariant=user androidboot.bootdevice=7824900.sdhci androidboot.baseband=apq mdss_mdp3.panel=1:dsi:0:qcom,mdss_dsi_boe6d00_454p_cmd:1:none androidboot.vib_enable`



```
mullet:/ $ mount
rootfs on / type rootfs (ro,seclabel,size=205256k,nr_inodes=51314)
tmpfs on /dev type tmpfs (rw,seclabel,nosuid,relatime,size=220720k,nr_inodes=55180,mode=755)
devpts on /dev/pts type devpts (rw,seclabel,relatime,mode=600)
proc on /proc type proc (rw,relatime,gid=3009,hidepid=2)
sysfs on /sys type sysfs (rw,seclabel,relatime)
selinuxfs on /sys/fs/selinux type selinuxfs (rw,relatime)
debugfs on /sys/kernel/debug type debugfs (rw,seclabel,relatime)
none on /acct type cgroup (rw,relatime,cpuacct)
tmpfs on /mnt type tmpfs (rw,seclabel,relatime,size=220720k,nr_inodes=55180,mode=755,gid=1000)
none on /config type configfs (rw,relatime)
none on /dev/cpuctl type cgroup (rw,relatime,cpu)
adb on /dev/usb-ffs/adb type functionfs (rw,relatime)
/dev/block/mmcblk0p21 on /system type ext4 (ro,seclabel,relatime,discard,data=ordered)
/dev/block/mmcblk0p23 on /cache type ext4 (rw,seclabel,nosuid,nodev,noatime,data=ordered)
/dev/block/mmcblk0p33 on /data type ext4 (rw,seclabel,nosuid,nodev,noatime,discard,noauto_da_alloc,data=ordered)
/dev/block/mmcblk0p22 on /persist type ext4 (rw,seclabel,nosuid,nodev,noatime,data=ordered)
/dev/block/mmcblk0p1 on /firmware type vfat (ro,context=u:object_r:firmware_file:s0,relatime,uid=1000,gid=1000,fmask=0337,dmask=0227,codepage=437,iocharset=iso8859-1,shortname=lower,errors=remount-ro)
/dev/block/mmcblk0p33 on /oem type ext4 (rw,seclabel,nosuid,nodev,noatime,discard,noauto_da_alloc,data=ordered)
tmpfs on /storage type tmpfs (rw,seclabel,relatime,size=220720k,nr_inodes=55180,mode=755,gid=1000)
/data/media on /mnt/runtime/default/emulated type sdcardfs (rw,nosuid,nodev,noexec,noatime,fsuid=1023,fsgid=1023,gid=1015,multiuser,mask=6,derive_gid)
/data/media on /storage/emulated type sdcardfs (rw,nosuid,nodev,noexec,noatime,fsuid=1023,fsgid=1023,gid=1015,multiuser,mask=6,derive_gid)
/data/media on /mnt/runtime/read/emulated type sdcardfs (rw,nosuid,nodev,noexec,noatime,fsuid=1023,fsgid=1023,gid=9997,multiuser,mask=23,derive_gid)
/data/media on /mnt/runtime/write/emulated type sdcardfs (rw,nosuid,nodev,noexec,noatime,fsuid=1023,fsgid=1023,gid=9997,multiuser,mask=7,derive_gid)
```

```
1|mullet:/ $ df
Filesystem            1K-blocks   Used Available Use% Mounted on
rootfs                   205256   3584    201672   2% /
tmpfs                    220720    512    220208   1% /dev
tmpfs                    220720      0    220720   0% /mnt
/dev/block/mmcblk0p21   1186368 875884    281716  76% /system
/dev/block/mmcblk0p23     60400    804     58288   2% /cache
/dev/block/mmcblk0p33   1966912 435460   1515068  23% /data
/dev/block/mmcblk0p22     16048    220     15420   2% /persist
/dev/block/mmcblk0p1      65488  22128     43360  34% /firmware
/data/media             1966912 435460   1515068  23% /storage/emulated
```
```
(bootloader) all:
(bootloader) version : 0.5
(bootloader) battery-soc-ok : yes
(bootloader) battery-voltage : 4274586
(bootloader) variant : MTP eMMC
(bootloader) secure : no
(bootloader) version-baseband : N/A
(bootloader) version-bootloader : MULLET_032
(bootloader) display-panel : boe6d00_454p_cmd
(bootloader) charger-screen-enabled : 1
(bootloader) max-download-size :        0xfa00000
(bootloader) partition-type:cache : ext4
(bootloader) partition-size:cache :      0x4000000
(bootloader) partition-type:userdata : ext4
(bootloader) partition-size:userdata :   0x7befbe00
(bootloader) partition-type:system : ext4
(bootloader) partition-size:system :     0x4cccd000
(bootloader) serialno : a93cb3d
(bootloader) kernel : lk
(bootloader) slot-retry-count : N/A
(bootloader) slot-unbootable : N/A
(bootloader) slot-successful : N/A
(bootloader) slot-count : N/A
(bootloader) current-slot : N/A
(bootloader) has-slot : N/A
(bootloader) off-mode-charge : N/A
(bootloader) unlock : N/A
(bootloader) product : mullet
all: end
Finished. Total time: 0.029s
```