# iTop-4418内核及uBoot源代码修改日志：开机画面

开机画面需要导出为24位色深的Windows BMP格式位图。随后替换`device/nexell/drone2/boot`目录下的`logo.bmp`文件。

`device/nexell/drone2/boot`目录下的`update.bmp`文件描述了系统处于Fastboot状态时显示的图像，亦可一并更改。

在特定情况下，可能会加载`device/nexell/drone2/boot`目录下的`logo_800_1280.bmp`文件作为开机画面，可以一并替换，或将`linux/bootloader/u-boot-2014.07/include/configs/s5p4418_drone2.h`中的`CONFIG_CMD_LOGO_800_1280`定义，从`ext4load mmc 2:1 0x47000000 logo_800_1280.bmp; drawbmp 0x47000000`，改为`ext4load mmc 2:1 0x47000000 logo.bmp; drawbmp 0x47000000`。