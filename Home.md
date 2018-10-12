# to start the DB 
``` 
docker run -v /home/pi/mysql:/var/lib/mysql -e MYSQL_DATABASE=PooltempDB -e MYSQL_USER=pooltempServer -e MYSQL_PASSWORD=root -e MYSQL_ROOT_PASSWORD=root --name PooltempMySQL -p 3306:3306 --restart=always hypriot/rpi-mysql
```

# to start the server
```
java -jar PooltempServer_v2-0.0.1-SNAPSHOT.jar --spring.config.location=application.properties
```