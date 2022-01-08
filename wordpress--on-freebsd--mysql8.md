 create database wordpress;

CREATE USER wpuser@localhost IDENTIFIED BY 'password';

GRANT ALL PRIVILEGES ON wordpress.* TO wpuser@localhost；
FLUSH PRIVILEGES;
   比如root:z
        wpuser:shilylt