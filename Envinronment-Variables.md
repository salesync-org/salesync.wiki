This guide provides an overview of the environment variables used by each service within the project. It also outlines recommended practices for organizing these variables.
# List of all environment variables
## `api-gateway` service
1. `AUTH_SERVER_URL`:  URL of the `authentication` service.
1. `EUREKA_SERVER_URL`: URL of the Eureka (Service Discovery) Server.
## `authentication` service
Before configuring environment variables for the `authentication` service, you must generate an RSA256 key pair to verify authenticated requests.

### Generating a Keystore
To create a `.jks` keystore file, run the following command:

       keytool -genkey -keyalg RSA -v -keystore mykeystore.jks -alias mykey

You may customize the `-alias` and `-keystore` values. You will be prompted to create a password and security answers for the keystore file, enter your preferred password.

In order for other services to confirm the validity of tokens generated through `authentication` service with this keystore, you'll also need a public key file in **PEM** format. Use the following command:

       keytool -exportcert -alias mykey -keystore mykeystore.jks -rfc -file publickey.pem
Replace `mykey` with the alias you chose earlier and `mykeystore.jks` with the filename you used for the keystore. You can choose a different filename for `publickey.pem` if you prefer.

When prompted, enter the password you created to access the keystore file.


### Environment variables
1. `KEYSTORE_PATH`: Path to the created `.jks` keystore file.
1. `KEYSTORE_PASSWORD`: The password entered while creating the keystore file.
1. `KEYSTORE_ALIAS`:  The `alias` value used when creating the keystore file.
1. `KEYCLOAK_HOST`: Address of your KeyCloak's server.
1. `KEYCLOAK_ADMIN_USER`:  Username for the KeyCloak administrator account.
1. `KEYCLOAK_ADMIN_PASSWORD`: Password for the KeyCloak administrator account.
1. `MAIL_SERVER_HOST`: Hostname or IP address of your custom mail server (used for sending mail verification).
1. `MAIL_SERVER_PORT`: Port number for your mail server.
1. `DEFAULT_MAIL_DOMAIN`: Mail domain name for outgoing email messages.
1. `MAIL_SERVER_USER`: User ID for accessing the mail server.
1. `MAIL_SERVER_PASSWORD`: Password for the mail server user.
1. `DB_HOST`: URL of the PostgreSQL Database Instance.
1. `DB_PORT`: Port number used to access the database instance.
1. `DB_NAME`: Name of the database used by the `authentication` service for CRUD operations.
1. `DB_USER`: Database access account username.
1. `DB_PASSWORD`: Database access account password.

## `notification-service` service
1. `DB_HOST`: URL of the PostgreSQL Database Instance.
1. `DB_PORT`: Port number used to access the database instance.
1. `DB_NAME`: Name of the database used by the `notification-service` service for CRUD operations.
1. `DB_USER`: Database access account username.
1. `DB_PASSWORD`: Database access account password.
1. `RABBITMQ_HOST`: Address of your RabbitMQ's server.
1. `RABBITMQ_PORT`: Port number of your RabbitMQ's server.
1. `RABBITMQ_USER`: Username for the RabbitMQ administrator account.
1. `RABBITMQ_PASSWORD`:  Password for the RabbitMQ administrator account.

## `type-service` service
1. `DB_HOST`: URL of the PostgreSQL Database Instance.
1. `DB_PORT`: Port number used to access the database instance.
1. `DB_NAME`: Name of the database used by the `type-service` service for CRUD operations.
1. `DB_USER`: Database access account username.
1. `DB_PASSWORD`: Database access account password.
1. `RABBITMQ_HOST`: Address of your RabbitMQ's server.
1. `RABBITMQ_PORT`: Port number of your RabbitMQ's server.
1. `RABBITMQ_USER`: Username for the RabbitMQ administrator account.
1. `RABBITMQ_PASSWORD`:  Password for the RabbitMQ administrator account.
1. `EUREKA_SERVER_URL`: URL of the Eureka (Service Discovery) Server.
1. `EUREKA_SERVER_HOST`: Address of the server address from which `type-service` is deployed or run on.
1. `TOKEN_KEY_LOCATION`: Path to the created public key `.pem` file.

## `record-service` service
1. `DB_HOST`: URL of the PostgreSQL Database Instance.
1. `DB_PORT`: Port number used to access the database instance.
1. `DB_NAME`: Name of the database used by the `record-service` service for CRUD operations.
1. `DB_USER`: Database access account username.
1. `DB_PASSWORD`: Database access account password.
1. `RABBITMQ_HOST`: Address of your RabbitMQ's server.
1. `RABBITMQ_PORT`: Port number of your RabbitMQ's server.
1. `RABBITMQ_USER`: Username for the RabbitMQ administrator account.
1. `RABBITMQ_PASSWORD`:  Password for the RabbitMQ administrator account.
1. `EUREKA_SERVER_URL`: URL of the Eureka (Service Discovery) Server.
1. `EUREKA_SERVER_HOST`: Address of the server address from which `record-service` is deployed or run on.
1. `TOKEN_KEY_LOCATION`: Path to the created public key `.pem` file.

# Setting environment variables
## Configuring Environment Variables for Java Applications
To configure environment variables when running a Java application, follow these steps:
1. Create a file named `application-local.properties`.
2. Store all the variable values in the file as shown in the example below:

```properties
DB_HOST=localhost
DB_PORT=5432
DB_NAME=type-service
DB_USER=admin
DB_PASSWORD=admin
...
```

1. When executing the `java -jar` command, reference the created Spring profile file as follows:

       java -jar application.jar --spring.profiles.active=local --spring.config.location=C:/path/to/application-local.properties
Replace `/path/to/application-local.properties` with the actual path to your file and customize `local` with your preferred profile name.

## Configuring Environment Variables for Docker Containers
To configure environment variables when running a Docker container, proceed as follows:
1. Create a file named `local.env`.
1. Store all the variable values in the file as illustrated below:

```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=type-service
DB_USER=admin
DB_PASSWORD=admin
...
```

When executing `docker run` command, reference the created `local.env` file:

       docker run --env-file C:/path/to/your/local.env type-service:latest
Replace `/path/to/your/local.env` with the actual path to your file.
Replace `type-service:latest` with the image name of the service you intend to run. Additional guidance on creating Docker images can be found [here](https://github.com/salesync-org/salesync/wiki/Build-And-Run-With-Container).