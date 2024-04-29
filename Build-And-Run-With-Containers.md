This guide outlines the process of creating and deploying Docker images for each service within the project.

Each service resides in one of the following subfolders:
- `./back-end/back-end/authentication`
- `./back-end/back-end/notification-service`
- `./back-end/back-end/type-service`
- `./back-end/back-end/record-service`
- `./back-end/back-end/api-gateway`

# Building the service
1. Navigate to the respective subfolder listed above.
1. Execute the following command to build a Docker image for the service using the Dockerfile located in the same folder:

       docker buildx build . -t service:latest
1. Replace `service` and `latest` with  your preferred image name and tag. The builder will perform an initial full build and provide a success message upon completion.
# Running the service
1. Set up the necessary environment variables for the targeted service following the steps outlined [here](https://github.com/salesync-org/salesync/wiki/Envinronment-Variables).
1. Launch the Docker container using the built image:

       docker run -p 443:8083 --env-file path/to/your/local.env service:latest
Ensure that `443` and `8083` correspond to the exported port and internal service port, respectively. Replace `path/to/your/local.env` with the actual location of the `.env` file created separately for each service. For information on the ports exposed by each service, refer to [this page](#).