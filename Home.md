# to start the DB 
``` 
docker run -v /home/pi/mysql:/var/lib/mysql -e MYSQL_DATABASE=PooltempDB -e MYSQL_USER=pooltempServer -e MYSQL_PASSWORD=root -e MYSQL_ROOT_PASSWORD=root --name PooltempMySQL -p 3306:3306 --restart=always hypriot/rpi-mysql
```