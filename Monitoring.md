## Monitoring

To monitor the liveness of containers the following endpoints are suggested

| Service Type      | Example Monitoring | Description |
|-------------------|--------------------|-------------|
| Spring services   | <pre>curl --fail --silent localhost:9000/actuator/health \| grep UP \|\| exit 1</pre> | Spring Boot Actuator is integrated into the services, provding the basic health endpoint by default |
| RabbitMQ          | <pre>rabbitmq-diagnostics -q ping</pre> | Basic RabbitMQ healthcheck |
| ACA-Py            | <pre>curl --fail http://aca-py:9020/status/live \|\| exit 1</pre> | ACA-Py provides liveness and readiness probes |
| Angular frontends | <pre>curl --fail --silent localhost:80 -o "/dev/null" \|\| exit 1</pre> | Basic check if the frontends are giving back a HTTP 200 response |

For detailed example please see the [Docker Compose](https://github.com/SSI-Solutions/vcms/blob/master/docker/docker-compose.yml) file directly.
