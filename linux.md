* 常用快捷键  
  mount     挂载    
  umount    卸载  
  fdisk -l     查看分区情况  
  df -h        查看分区使用情况  
  netstat -nat | grep 8080   查看端口使用情况    
* 用户权限  
  sudo passwd root     创建root密码  
  su-                  切换到root用户  
  
* 软件安装  
  apt-get install openssh-server 安装ssh服务 

*  .tar.gz安装  tar -zxf ..  
*  .tar.xz安装  xz -d ..,tar -xvf ..  
   
* 安装mysql  
1. apt-get install mysql-server  
2. apt-get install mysql-client    
3. apt-get install libmysqlclient-dev  
4. vi /etc/mysql/mysql.conf.d/mysqld.cnf  编辑mysql配置文件  
5. mysql>use mysql;  
6. mysql>update user set host = '%' where user = 'root';  
7.  FLUSH PRIVILEGES;  
* mysql 使用    
  netstat -tap | grep mysql  查看mysql是否运行  
  mysql -u root -p  登录  
  show databases;   显示数据库  
  use database name;  使用数据库  
  show tables;  显示表  
  creat database name; 创建数据库  
  source /home/xx.sql;  跑脚本  
  exit;  退出  
  service mysql start/stop  

* rabbitMQ
1. 下载镜像:
2. docker pull rabbitmq:management
3. 创建容器使用如下命令：
4. docker run -d --name rabbitmq -p 5671:5671 -p 5672:5672 -p 4369:4369 -p 25672:25672 -p 15671:15671 -p 15672:15672 
rabbitmq:management
   
 
* 防火墙  
  ufw disable/enable               关闭/打开防火墙   
  ufw status  查看状态  
  ufw allow 8080   允许端口  
  ufw delete allow  8080 删除允许  
  deny proto tcp from 192.168.0.1 to 192.168.10.103 port  22 允许ip段  
  sudo ufw allow from 192.168.254.254 允许某特定 IP  
  sudo ufw delete allow from 192.168.254.254 删除上面的规则    
  
* 进程  
  netstat -antup  查看所有进程  
  kill pid  杀死进程  
  kill -9 pid  绝杀  

* VI编辑器  
  esc ：q! 退出不保存  
  esc ： wq 保存退出
  insert  光标前插入  
  a  光标后插入  
  x  删除光标前一个字符  
  shift + g 跳到最后    
  gg  跳到首行
  /字符串   查找  
  n  查找下一个  

* FTP  
  ftp  192.168.153.130   
  cd /home/xx   (linux)    
  lcd /d:/xx  
  pwd  显示所在目录  
  !dir  查看文件夹内容   
  get xx  
  put xx  
* Tomcat  
>  创建start.sh   
  #!/bin/sh  
  if [ -f $HOME/.bash_profile ];then  
   . $HOME/.bash_profile >/dev/null  
  else  
  . $HOME/.profile >/dev/null  
  fi  
  echo "------------------------------------------------------------"  
  export PORTAL_HOME=$PWD  
  echo   PORTAL_HOME=$PORTAL_HOME  
  export JAVA_HOME=$PWD/jdk1.8.0_111  
  export JRE_HOME=$PWD/jdk1.8.0_111  
  export JAVA_BINDIR=$PWD/jdk1.8.0_111  
  export JAVA_ROOT=$PWD/jdk1.8.0_111  
  ./tomcat8.0.38/bin/startup.sh  
  echo "Tomcat has been started ......"  
  echo "------------------------------------------------------------"  

> stop.sh  
  echo "------------------------------------------------------------"  
  echo "Tomcat will be stopped ......"  
  echo "Please wait a moment........."  
  ps -ef | grep tomcat |awk '{print $2}' |while read pid  
	  do  
                kill -9  $pid  
        done  
  echo "Tomcat has been stopped ......"  
  echo "------------------------------------------------------------"  
 