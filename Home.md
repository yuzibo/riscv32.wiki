Welcome to the yubos riscv32 wiki!

# 0 build qemu
1. git clone git://git.busybox.net/buildroot
2. make qemu_riscv32_virt_defconfig
3. make
4. cd output/images/ 
5. modify `start-qemu.sh` 

# 1 download riscv32 image

[pre-built Debian riscv32 ext2 image](https://drive.google.com/file/d/19mZld9U5IfaKI-seApFcGscPNliabfYh/view?usp=share_link)

# 2 start qemu
Modify  `start-qemu.sh` as following:

Change 
`-append "rootwait root=/dev/vda ro"`
into 
`-append "init=/lib/systemd/systemd console=ttyS0 rw root=/dev/vda earlycon=sbi systemd.unit=runlevel1.target"`
then execute：

`sudo bash start-qemu.sh`

passwd: debian