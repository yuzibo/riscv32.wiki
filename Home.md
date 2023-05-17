Welcome to the yubos riscv32 wiki!

# Start
1. git clone git://git.busybox.net/buildroot
2. make qemu_riscv32_virt_defconfig
3. make
4. cd output/images/ 
5. Download Debian riscv32 image(Step 1)
6. modify `start-qemu.sh` (Step 2)

# 1 download riscv32 image
You can downlaod:
[pre-built Debian riscv32 ext2 image](https://drive.google.com/file/d/19mZld9U5IfaKI-seApFcGscPNliabfYh/view?usp=share_link)

Or to make an ext2/4 format image by hand:
```bash
0. wget https://mirror.iscas.ac.cn/vimeros/yubos-extra/sid-riscv32-yubos-rootfs.tar.gz
1. sudo apt install e2fsprogs
2. sudo dd if=/dev/zero of=debian_rootfs.ext2 bs=1M count=1024
3. sudo mkfs.ext2 debian_rootfs.ext2
4. sudo mkdir /tmp/temp
5. sudo mount -o loop debian_rootfs.ext2 /tmp/temp/
6. sudo tar zxvf sid-riscv32-yubos-rootfs.tar.gz -C /tmp/temp
7. sudo umount /tmp/temp
```
# 2 start qemu
Modify  `start-qemu.sh` as following:

Change 
`-append "rootwait root=/dev/vda ro"`
into 
`-append "init=/lib/systemd/systemd console=ttyS0 rw root=/dev/vda earlycon=sbi systemd.unit=runlevel1.target"`
then execute：

`sudo bash start-qemu.sh`

passwd: debian