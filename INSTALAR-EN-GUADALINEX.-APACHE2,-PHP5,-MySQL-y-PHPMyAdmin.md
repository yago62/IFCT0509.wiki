1)Instalamos Apache2 

 sudo apt-get install apache2 

2)Comprobamos que este Funcionando 
Escribiendo en la barra de direcciones del navegador lo siguiente 
http://localhost

3)Instalamos PHP5

 sudo apt-get install php5 

4)Reiniciamos APACHE
sudo service apache2 restart

5)Instalamos MySQL

 sudo apt-get install mysql-server
 sudo mysql_install_db
 sudo mysql_secure_installation
6)  Reiniciamos apache nuevamente
sudo service apache2 restart

7)Instalamos PHMyadmin 

 sudo apt-get install phpmyadmin 

A)En ete paso hay que indica a phpmyadmin que va a trabajar bajo apache2 tecleamos la barra espaciadora para marcar "*" 
B)Preguntara si deseamos configurar la base de datos para trabajar con "bdconfig-common le decimos que si" 

8)Reiniciamos apache2 Nuevamente 
sudo service apache2 restart
Para acceder en phpmyadmin escribimos en la barra de direcciones 

http://localhost/phpmyadmin 
Para comprobar que estoy dentro de MySQL en la maquina de Guadalinex:
mysql -u root -p.

http://grabilla.com/05204-efaa7e99-d402-4ae1-b5c7-6f3cbbdf8211.html