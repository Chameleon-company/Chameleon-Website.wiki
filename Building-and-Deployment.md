### Scope

The scope of this Wiki encompasses the description, configuration, and orchestration of the CI/CD pipeline, as well as the details regarding the deployment of our application onto cloud-based environments. It is designed to be a reference for developers, and stakeholders involved in the project's development, deployment, and maintenance phases.

### Pipeline Overview

GitHub Actions serves as the CI/CD tool, orchestrating the deployment process. It automates the build, test, and deployment workflows for our application, triggering the deployment to GCP upon successful completion of CI tasks.

#### CI

The CI/CD pipeline, orchestrated through GitHub Actions, automates the process from code changes to deployment. When a developer creates a Pull Request (PR) with commits, GitHub Actions triggers the pipeline, beginning with running unit tests on an Ubuntu environment. Upon merging the PR, the pipeline proceeds to build a Docker image containing Nginx and the React frontend application. Finally, the built Docker image is pushed to Google Cloud Platform's (GCP) Container Registry.

![image](https://github.com/Chameleon-company/Chameleon-Website/assets/54379338/f14ea1be-efc0-4160-9dde-636f2dedc81d)

#### CD

The app will be containerized using Docker. This would ensure consistency across various environments and would simplify deployment to container-based platform (GCP's Cloud Run).

![image](https://github.com/Chameleon-company/Chameleon-Website/assets/54379338/b7f51a85-9612-41ae-ac4b-940ef3eaff5f)

##### Google Container Registry
Container Image Hosting: Docker images of our application are stored securely in Google Container Registry, providing a private repository for our container images.

##### Cloud Run Service
Serverless Container Platform: Cloud Run hosts our Dockerized application as a serverless service. It automatically scales the application, managing infrastructure and ensuring high availability.


### Deployment Configuration

GitHub Actions Workflow
The deployment configuration within GitHub Actions involves:
- Building Docker Image: GitHub Actions builds the Docker image of the React app, tagging it for Google Container Registry.
- Pushing to Google Container Registry: The built Docker image is pushed to Google Container Registry, stored securely for deployment.
- Deploying to Cloud Run: Using GCP's Cloud Run CLI or API, the Docker image is deployed to Cloud Run, making our React app available as a serverless service.
