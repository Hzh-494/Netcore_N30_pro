# Netcore_N30_pro
Firmware(uboot,initramfs,firmware[proxy])

##1. SSH连接，WinSCP传/tmp
##2. mtd write <uboot文件路径> FIP
##3. sync && mtd erase ubi && reboot
##4. LAN口网线连电脑，IP 192.168.1.254，子网掩码 255.255.255.0
##5. TFTPD，initramfs放入TFTPD文件夹，重命名immortalwrt-mediatek-filogic-netis_nx30v2-initramfs.itb
##6. 等待自动上传完成并重启，此时后台可登录，用户名root，密码空
##7. Luci界面上传固件
##8. 等待重启，连接wifi，设置密码，可用
