  安装其它软件
pkg install curl
  pkg install pkg_rmleaves
pkg install git

pkg install npm
cd /usr/ports/databases/phppgadmin/ && make install clean

pkg install portmaster
   二安装tomcat9
pkg install -y tomcat9
cd /usr/local/apache-tomcat-9.0/conf 
ee server.xml文件修改端口从8080到9999

  三 安装mysql8
git clone https://github.com/Adminbyaccident/FAMP.git
chmod +x install-mysql80-freebsd.sh

https://github.com/Adminbyaccident/FAMP/blob/master/install-mysql80-freebsd.sh
cat /root/db_root_pwd.txt
use mysql ;
update user set authenticication_string="" where user="root"
#先把密码设置为空字符串，不让后面修改密码会报错
flush privileges; #这个刷新非常有必要，不让后面的ALTER就会报错

设置空密码后，更新权限 再用下面语句改密码
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '密码';