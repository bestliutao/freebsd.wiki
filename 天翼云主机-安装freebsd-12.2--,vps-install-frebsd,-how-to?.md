一 下载 mfsbsd-12.2-RELEASE-amd64.img，迅雷或者ＩＤＭ　都可以，随你。
https://mfsbsd.vx.sk/files/images/12/amd64/mfsbsd-12.2-RELEASE-amd64.img
winscp  上传mfsbsd-12.2-RELEASE-amd64.img到linux,
dd if=mfsbsd-12.2-RELEASE-amd64.img of=/dev/vda bs=1m
复制到vda,reboot

等机器能ping通的时候，你就可以用ssh连上去了，端口22，用户root，密码mfsroot


二  进入内存的FREEBSD 系统
  mkdir -p /usr/freebsd-dist
   cd /usr/freebsd-dist

去网站下载文件https://download.freebsd.org/ftp/releases/amd64/12.2-RELEASE

winscp上传　lib32.txz　　base.txz等,实际有lib32.txz就可以了

具体文件如下
 http://ftp.freebsd.org/pub/FreeBSD/releases/amd64/12.2-RELEASE/MANIFEST 

 https://download.freebsd.org/ftp/releases/amd64/12.2-RELEASE/kernel.txz
 https://download.freebsd.org/ftp/releases/amd64/12.2-RELEASE/base.txz
 https://download.freebsd.org/ftp/releases/amd64/12.2-RELEASE/lib32.txz
 https://download.freebsd.org/ftp/releases/amd64/12.2-RELEASE/src.txc
上传完毕bsdinstall  常规安装

三　后续改ｓｓｈ　端口
ee  /etc/ssh/ssh_config
改22 为2222

/etc/rc.d/sshd restart