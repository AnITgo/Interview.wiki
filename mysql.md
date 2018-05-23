## You must reset your password using ALTER USER statement before executing this statement.
mysql 8.0.11执行sql时报错
解决办法：
1. ALTER USER 'root'@'localhost' IDENTIFIED BY '新密码' PASSWORD EXPIRE NEVER;  //密码永不过期
2. ALTER USER 'root'@'localhost' IDENTIFIED BY '新密码' PASSWORD EXPIRE;  //密码有过期时间

## mysql 5.5
在bin目录下./mysql -u root -p   //进入数据库，需输入密码，默认密码为空
create DATABASE pluto   //新建数据库pluto
use pluto // 进入数据库pluto
source 文件路径 //执行指定路径的sql语句

