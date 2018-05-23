## You must reset your password using ALTER USER statement before executing this statement.
mysql 8.0.11执行sql时报错
解决办法：
1. ALTER USER 'root'@'localhost' IDENTIFIED BY '新密码' PASSWORD EXPIRE NEVER;  //密码永不过期
2. ALTER USER 'root'@'localhost' IDENTIFIED BY '新密码' PASSWORD EXPIRE;  //密码有过期时间