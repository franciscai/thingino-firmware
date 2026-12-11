## 1\. 硬件规格与关键发现

* **主板型号**：`LYC20-A0-A`（三层堆叠结构：顶层灯驱板 `LYC20-A0-B` \+ 中层 PoE 板 `Smart POE BQTX_3822H3` \+ 底层核心板 `LYC20-A0-A`）  
* **主控 / 内存**：`Ingenic T31N`（64MB RAM，分配 `mem=40M` / `rmem=24M`）  
* **闪存芯片**：复旦微 `FM25Q128A`（16MB SPI NOR Flash，SOP-8 208mil，位于主控旁灰白导热硅胶垫下方）  
* **图像传感器**：`JXQ03`（300 万像素，原生 `2304×1296`，MIPI 接口，参数 `data_interface=1 shvflip=1`）  
* **有线网卡 PHY**：`MOTORCOMM 8Z18201`（无外接晶振，由 T31 提供 50MHz RMII 时钟，`phy_id = 0x00000128`，硬件复位脚 `GPIO 57`）  
* **PoE 常见硬件故障排查**：若接 PoE 无反应、但主机外接 12V 正常，重点检查中层 PoE 板上的 `SD4932BTR`（SOP-7，常对角击穿短路）及周边 `NP4N10`、`MB10F`。修复后务必使用标准 802.3af PoE 交换机，淘汰原配廉价无保护 PoE 供电盒。

## 2\. 硬件引脚与串口定义（实测确认）

* **真实串口（UART1，**`115200 8N1`**）**：  
  ⚠️ **不要接主板上的 4 针白座子（**`RX/TX/GND/RST`**，原厂未启用）**；真正的解锁调试串口位于 `ICR_B` 插座旁边的 **3 个裸露橙色铜圆孔焊盘**（1 个 `GND`，2 个 `3.3V` 收发脚）。  
* **实测外设 GPIO 映射表**（⚠️ 切勿扫描/操作 `12~18`、`20`、`23~28`、`32~48`、`55~57`，会断网/黑屏/卡串口）：  
  * `white`（白光补光灯）：`49`（高电平亮）  
  * `ir850`（850nm 红外灯）：`50`（高电平亮）  
  * `ircut`（红外滤光片）：`"53 52"`（⚠️ `"52 53"` 极性反）  
  * `led_b`（蓝状态灯）：`59`（低电平亮）  
  * `led_r`（红状态灯）：`60`（低电平亮）  
  * `eth`（网卡复位）：`57`（`active_low: true`，刷入后需设 `toggle: false`）  
* 

## 3\. 原厂全盘备份（16MB，零风险）

1. 准备一张 `≤32GB` 的 FAT32 格式 TF 卡插进主板卡槽，接上 TTL 串口（仅接 `TX/RX/GND`）和 `12V` 供电。  
2. 开机打断进入原厂 `isvp_t31#`，临时通过 `init=/bin/sh` 进入 Root Shell（**不执行** `saveenv`）：  
3. Text

```
watchdog 0
setenv bootargs console=ttyS1,115200n8 mem=42496K@0x0 rmem=23040K@0x2980000 init=/bin/sh rootfstype=squashfs root=/dev/mtdblock6 rw mtdparts=jz_sfc:256K(uboot),64K(env),1280K(kernel),1280K(_kernel),6016K(app),6016K(_app),832K(romfs),512K(config),64k(crc),64K(license)
sf probe 0; sf read 0x80600000 0x50000 0x140000; bootm 0x80600000
```

5.   
6. 进入 `~ #` 后生成节点并导出完整 16MB 闪存到 TF 卡：  
7. Sh

```
mount -t proc proc /proc
mount -t sysfs sys /sys
mount -t tmpfs tmpfs /dev
mknod /dev/console c 5 1
mknod /dev/null c 1 3
mdev -s
mount -t vfat /dev/mmcblk0p1 /mnt
cat /dev/mtd0 /dev/mtd1 /dev/mtd2 /dev/mtd3 /dev/mtd4 /dev/mtd5 /dev/mtd6 /dev/mtd7 /dev/mtd8 /dev/mtd9 > /mnt/lyc20_backup_16m.bin
sync
ls -l /mnt/lyc20_backup_16m.bin   # 必须严格等于 16777216 字节
umount /mnt
```

9. 

## 4\. 固件编译关键点（基于 Thingino `ciao` 分支）

1. **必须使用** `JZ_MAC_V13`**（50MHz RMII）**：`V12`（`jz_mac.c`）第 861 行存在 `#if defined(CONFIG_jz_MAC_RMII)` 小写拼写 Bug，会导致按 MII 模式跑。  
2. **必须为内核打入** `0x00000128`**（**`YT8512` **/** `8Z18201`**）防休眠与 RMII 时钟补丁**：  
   在 `drivers/net/phy/phy_device.c` 的 `genphy_config_init()` 末尾补充扩展寄存器初始化（解决无 `tftpboot` 时不联网及 2 秒掉线 `Link is Down` 问题）：  
   * `ExtReg 0x27` 清除 bit 15（关闭自动休眠）  
   * `ExtReg 0x50` 置位 bit 6（`0x27 -> 0x67`，启用 RMII 50MHz PLL）  
   * `ExtReg 0x4000` 置位 bit 4（`0x02 -> 0x12`，开启 RMII 模式）  
3. 

## 5\. 免编程器安全刷机步骤（保留原厂前 320KB U-Boot）

1. **制作去 U-Boot 镜像**（跳过前 `0x50000` 字节，保留原厂 `256K uboot + 64K env`，永不变砖）：  
2. Bash

```
dd if=thingino-lingyan_lyc20_t31n_jxq03_eth.bin of=thingino-no-uboot.bin bs=65536 skip=5
# 大小必须为 16449536 字节 (0xFB0000)
```

4.   
5. **拷贝** `thingino-no-uboot.bin` **到 FAT32 TF 卡根目录**，插卡开机进 `isvp_t31#`，**逐行粘贴**（切勿多行一起粘，防串口缓冲区丢字）：  
   * **永久移除原厂** `pfs check` **校验并写入 Thingino 引导参数**（每次重启等待 3 秒）：  
   * Text

```
setenv bootdelay 3
setenv bootargs mem=40M@0x0 rmem=24M@0x2800000 console=ttyS1,115200n8 panic=2 root=/dev/mtdblock3 rootfstype=squashfs init=/init mtdparts=jz_sfc:256k(boot),64k(env),1600k(kernel),4480k(rootfs),9984k(data),16384k@0(all)
setenv bootcmd 'watchdog 0;sf probe 0;sf read 0x80600000 0x50000 0x190000;bootm 0x80600000'
saveenv
```

   *   
   * **刷入固件并重启**：  
   * Text

```
mmcinfo
fatload mmc 0:1 0x80600000 thingino-no-uboot.bin
sf probe 0
sf erase 0x50000 0xFB0000
sf write 0x80600000 0x50000 0xFB0000
reset
```

   *   
6. *(注：后续若仅更新 `uImage` 内核，只需对 `0x50000` 长度 `0x190000` 擦写即可。)*

## 6\. 系统初始化配置（GPIO、黑白夜视、开机熄灯）

开机后使用浏览器（`http://摄像头IP`，`root`/`root`）或 `ssh root@摄像头IP` 登录配置：

1. **写入硬件 GPIO 与夜视控制开关**：  
2. Sh

```
jct /etc/thingino.json set gpio.eth.toggle false
jct /etc/thingino.json set gpio.white 49
jct /etc/thingino.json set gpio.ir850 50
jct /etc/thingino.json set gpio.ircut "53 52"
jct /etc/thingino.json set daynight.controls.white false
jct /etc/thingino.json set daynight.controls.ir940 false
```

4.   
   *(若需要白光全彩夜视，可手动在网页开启或改 `daynight.controls.white` 为 `true`。)*  
5. **修复** `JXQ03` **夜间黑白模式发紫偏红（修改** `/sbin/color`**）**：  
   在 `switch_to_color()` 增加 `imp-control saturation 128`，在 `switch_to_monochrome()` 增加 `imp-control saturation 0`：  
6. Sh

```
cat << 'EOF' > /sbin/color
#!/bin/sh
MODE_FILE="/tmp/colormode.txt"
[ -f "$MODE_FILE" ] || touch "$MODE_FILE"

switch_to_color() {
        imp-control ispmode 0
        imp-control saturation 128
        echo "1" >"$MODE_FILE"
}

switch_to_monochrome() {
        imp-control ispmode 1
        imp-control saturation 0
        echo "0" >"$MODE_FILE"
}

case "$1" in
        0 | off | night) switch_to_monochrome ;;
        1 | on | day)    switch_to_color ;;
        ~ | toggle)      [ "$(cat "$MODE_FILE")" -eq 1 ] && switch_to_monochrome || switch_to_color ;;
        status)          cat "$MODE_FILE" ;;
        \? | read)       cat "$MODE_FILE" | tr -d '\n' ;;
        *)               echo "Usage: $0 [on|off|toggle|status|read]" >&2; exit 1 ;;
esac
exit 0
EOF
chmod +x /sbin/color
```

8.   
9. **开机熄灭红蓝状态指示灯（写入** `/etc/rc.local`**）**：  
10. Sh

```
printf '#!/bin/sh\ngpio set 59 1\ngpio set 60 1\nexit 0\n' > /etc/rc.local
chmod +x /etc/rc.local
```

12.   
13. **昼夜切换阈值推荐（**`Photosensing Config`**）**：  
    保持 `night_threshold = 25~30`、`day_threshold = 50~55`（注意：`day_threshold` 必须高于夜间开红外灯后的环境反光读数，防止夜间循环误切）。

## 7\. 64MB 内存稳定推流核心优化（`/etc/prudynt.user.json`）

针对 `mem=40M / rmem=24M` 显存紧张导致的 10 秒断流、黑屏、endpoint 撞车问题，需锁定单帧缓冲并将抓图迁至子码流：

1. 备份并编辑 `/etc/prudynt.user.json`（保留原文件中的 `audio`、`osd`、`motion` 其他配置）：  
   * `stream0`：`"rtsp_endpoint": "ch0"`, `"width": 1920`, `"height": 1080`, `"mode": "CBR"`, `"bitrate": 1500`, `"fps": 20`, `"gop": 20`, `"max_gop": 40`, `"buffers": 1`, `"audio_enabled": true`  
   * `stream1`：`"width": 768`, `"height": 432`, `"bitrate": 400`, `"buffers": 1`  
   * `stream2`：`"fps": 5`, `"jpeg_channel": 1`  
   * `motion`：`"enabled": false`  
2.   
3. 重启推流服务并验收日志：  
4. Sh

```
for s in /etc/init.d/*prudynt*; do "$s" restart; done
sleep 5
logread | grep "prudynt" | grep -v "RtspServer.cpp" | tail -n 25
```

6.   
   确认日志分别注册 `stream 0: ch0 (1500 kbps)` 与 `stream 1: ch1 (400 kbps)` 且无显存分配错误即可（验收后关闭网页预览页面节省性能）。

## 8\. 软路由 / NAS 录像存储（以 iStoreOS \+ U 盘为例）

* 若老 U 盘在 OpenWrt 挂载 `ext4` 报 `JBD2: no valid journal superblock found`，使用无日志格式化：`mkfs.ext4 -F -O ^has_journal /dev/sda1` 后通过 `block mount` 挂载到 `/mnt/sda1`。  
* 在软路由侧拉流（如 `go2rtc`/`mediamtx` 代理转发 `rtsp://软路由IP:8554/cam0` 配合录制与按容量循环删除，或 `ffmpeg -c:v h264` 软解探测后 `-c copy` 分段保存），避免在 64MB 摄像头端直接做重负载写盘。

