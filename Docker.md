# Local development with Docker

## Common errors

> ERROR: for router  Cannot start service router: driver failed programming external connectivity on endpoint ... Bind for 0.0.0.0:xx failed: port is already allocated

Another process is using the port xx. Quit that process or change the port mapping in `docker-compose.yml` or `docker-compose.override.yml`.