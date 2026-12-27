## RabbitMQ Container

eventhub-processor2 interacts with RabbitMQ. For processor development and rspec test's is required to have a running RabbitMQ environment.
Please follow these steps to build and run a container with a predefined virtual host, exchanges, and queues.

* Have docker (https://www.docker.com) or podman (https://podman.io) installed
* Run `bundle exec rake init` from the project root (or `./reset` in the docker folder)

The reset script uses docker if available and falls back to podman. To pick one explicitly: `CONTAINER_ENGINE=podman ./reset`. It can be run multiple times to get the container back into its initial state.

With docker you can alternatively use compose: `docker compose up -d`

Is the container running fine?
Go to http://localhost:15672 and login to RabbitMQ Management Console with guest/guest

Additional information for RabbitMQ image: https://hub.docker.com/_/rabbitmq/
