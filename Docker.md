> The Docker setup is not suitable for production, just for local development.

Besides using a local webserver you can use Docker Compose to start a webserver with a database to run your WordPress Scaffold project.

## Quick start with Docker

First checkout Wordpress Scaffold on your host:

```shell script
$ composer create-project grrr-amsterdam/wordpress-scaffold <project-name>
```

Build, create and start the containers:

```shell script
$ docker-compose up
```

Setup the environment:

```shell script
$ docker-compose exec php composer setup
```

Now visit [http://wordpress-scaffold.localhost](http://wordpress-scaffold.localhost) to see the result.

[`README.md`](https://github.com/grrr-amsterdam/wordpress-scaffold/blob/master/README.md) contains the basic steps to start using Docker. To run CLI commands as mentioned in the documentation you have to open a shell session on the php container.

```shell script
$ docker-compose exec php sh
```

You get a prompt with `php` and the source code available.

[The GRRR guidelines](https://guidelines.grrr.tech/docker/) contain additional information about our Docker setup.

## Performance on MacOS

On MacOS Docker is quite slow. That's due to I/O performance issues. To bypass those problems NFS could be used. Copy `docker-compose.development.yml` to `docker-compose.override.yml` and restart the containers. The volume use the NFS drivers to retrieve data. To configure NFS [read this tutorial on Medium](https://medium.com/@sean.handley/how-to-set-up-docker-for-mac-with-native-nfs-145151458adc).

## Connect to MySQL from your host

Add a port mapping to the `db` service. This makes port 3306 of the db container available on `127.0.0.1:1234`.

```Dockerfile
# docker-compose.override.yml
...
services:
  db:
    ...
    ports:
      - 1234:3306
...
```

Connect to the WordPress database from your host:

```shell script
$ docker-compose exec db mysql -uroot -u root -p your-database-name
# The password can be found in `docker-compose.yml`
```

## Common errors

> ERROR: for router  Cannot start service router: driver failed programming external connectivity on endpoint ... Bind for 0.0.0.0:xx failed: port is already allocated

Another process is using the port xx. Quit that process or change the port mapping in `docker-compose.yml` or `docker-compose.override.yml`.