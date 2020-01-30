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

## Additional information

To run CLI commands as mentioned in the documentation you have to open a shell session on the php container.

```shell script
$ docker-compose exec php sh
```

You get a prompt with `php` and the source code available.

[The GRRR guidelines](https://guidelines.grrr.tech/docker/) contain additional information about our Docker setup.