## Prerequisites
In order to download necessary tools, clone the repository, and install dependencies, you need network access. You will also need to first fork the repository if you're not one of our official project's members. The below instructions assume you have also cloned the forked repository into your local development environment.

You'll also need the following tools:
- Git
- Docker.
-  Maven + JDK `version >=17` (For Java Spring Boot services).
- A preinstalled KeyCloak server `version 24.0.1` (For `authentication` service).
- A RabbitMQ server instance (`version  >=3.x.x`).
- At least 1 PostgreSQL database instance `version >=16` (For `authentication`, `type-service`, `record-service` services.
- Node.js (npm) `version >=18.x.x and <19` (For front-end development and build). 

## Build And Run Backend Services
These are the services located within subfolders:
- `./back-end/back-end/authentication`
- `./back-end/back-end/notification-service`
- `./back-end/back-end/type-service`
- `./back-end/back-end/record-service`
- `./back-end/back-end/api-gateway`

### Installations Steps
1. Navigate to one of the above subfolders.
1. Run the following command to build the project using Maven:

       mvn clean package
1. Set up the necessary environment variables for the targeted service as the provided steps [here](https://github.com/salesync-org/salesync/wiki/Envinronment-Variables).

   The service would be successfully built if there's a display message that includes the phrase `BUILD COMPLETED` once the build is complete.
1. Run the `jar` package located inside the created `target` folder:

       cd target
       java -jar package-name.jar
## Build And Run Frontend Web Application
### Installation Steps
1. Navigate to the subfolder `./front-end`
1. Run the following command to install missing and outdated Node packages

       npm i
1. 
  * To run the project in your local development environment, run the command:

        npm run dev
  * To build the project for deployment process, run the command:
 
        npm run build