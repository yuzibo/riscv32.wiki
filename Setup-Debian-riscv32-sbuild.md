# 1. 前置条件
假设构建环境在amd64的主机上，需要提前安装支持 riscv32的组件：
1. [mmdebstrap](http://vimer.f3322.net:63015/yubos/rv32-dependency/mmdebstrap/)
2. [arch-test](http://vimer.f3322.net:63015/yubos/rv32-dependency/arch-test/)
3. [dpkg](http://vimer.f3322.net:63015/yubos/rv32-dependency/dpkg/)

# 2. 构建riscv32 chroot

```bash
sudo sbuild-createchroot --debootstrap=mmdebstrap --arch=riscv32  \
 --include=debian-ports-archive-keyring,ca-certificates,apt,apt-transport-https,init-system-helpers,debconf,usrmerge  \
 --make-sbuild-tarball=/srv/sid-riscv32-sbuild.tgz   \
 sid /tmp/chroots/sid-riscv32-sbuild/  \
http://vimer.f3322.net:63017/yubos-repo/
```