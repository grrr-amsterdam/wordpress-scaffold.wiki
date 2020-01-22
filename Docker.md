## Performance on MacOS

On MacOS Docker is quite slow. That's due to I/O performance issues. To bypass those problems NFS could be used. Copy `docker-compose.development.yml` to `docker-compose.override.yml` and restart the containers. create a NFS volume to access the application code. To configure NFS [read this tutorial on Medium](https://medium.com/@sean.handley/how-to-set-up-docker-for-mac-with-native-nfs-145151458adc).

A common reason 
```bash
# Create your personal configuration by coping the opinionated default configuration
cp docker-compose.development.yml docker-compose.override.yml
```

The default port for Apache is 40010. To change it replace 40010 at `services.front-end.ports` and change `services.php.environment.WP_HOME` accordingly.

The default port for MySQL is 40011. To change it replace 40011 at `services.db.ports`.

On MacOS Docker is quite slow. That's due to I/O performance issues. To bypass those problems NFS could be used. Uncomment the lines in `docker-compose.override.yml` to create a NFS volume to access the application code. To configure NFS [read this tutorial on Medium](https://medium.com/@sean.handley/how-to-set-up-docker-for-mac-with-native-nfs-145151458adc).

```bash
# Start Docker Compose
docker-compose up

# Open the website
open http://localhost:40010

## Connect to the database

Add a port mapping to the `db` service.

Connect to the WordPress database from host with root user by running 

mysql -h 127.0.0.1 -P 40011 -u root -p wordpress
# The password can be found in `docker-compose.yml`
```


## Common errors

> ERROR: for router  Cannot start service router: driver failed programming external connectivity on endpoint ... Bind for 0.0.0.0:xx failed: port is already allocated

Another process is using the port xx. Quit that process or change the port mapping in `docker-compose.yml` or `docker-compose.override.yml`.