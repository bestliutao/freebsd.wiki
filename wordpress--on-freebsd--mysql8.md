 create database wordpress;
ALTER USER 'wpuser'@'localhost' IDENTIFIED WITH mysql_native_password BY '你的密码';
GRANT ALL PRIVILEGES ON wordpress.* TO wpuser@localhost；
FLUSH PRIVILEGES;
   比如root:z
        wpuser:shilylt