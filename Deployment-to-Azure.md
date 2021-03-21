This project uses Docker to support easy deployment to Azure.

To deploy the project:

1. A SQL server is set-up on Azure in accordance with the project database specification.
2. The project connection string is changed to point to this online database.
3. The project image is published to the Azure Container Registry.
4. A Web Application server is set up on Azure, using the project image from ACR.