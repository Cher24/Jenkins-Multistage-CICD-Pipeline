# Jenkins Multi-Stage CI/CD Pipeline

A declarative Jenkins CI/CD pipeline (`Pipeline-as-Code`) demonstrating an end-to-end automated software delivery workflow—from build and quality checks to staging and production deployments with automated email notifications.

## Pipeline Architecture & Stages

1. **Build:** Compiles the application using **Maven**.
2. **Unit and Integration Tests:** Executes automated test suites via **JUnit** and triggers email notifications (`emailext`) with build logs attached upon success or failure.
3. **Code Analysis:** Performs static and performance quality checks (**JMeter**).
4. **Security Scan:** Runs automated security vulnerability checks and sends status reports via email.
5. **Deploy to Staging:** Deploys the verified build artifact to the staging environment.
6. **Integration Tests on Staging:** Validates end-to-end system behavior in staging.
7. **Deploy to Production:** Releases the validated build to the production environment.

## Key DevOps Concepts

* **Pipeline-as-Code:** Version-controlled declarative pipeline definition using Groovy syntax.
* **Automated Feedback Loops:** Post-build actions (`post { success / failure }`) configured to deliver real-time status alerts and build log attachments.
* **Environment Promotion:** Structured progression across Build, Staging, and Production gates.

## Usage

### Prerequisites

* Jenkins server with **Pipeline** and **Email Extension (`emailext`)** plugins installed
* Configured SMTP mail server in Jenkins system settings

### Running the Pipeline

1. Rename `jenkinsfile` to `Jenkinsfile` (if not already capitalized) and push it to the root of your repository.
2. In Jenkins, create a new **Pipeline** job and point **Pipeline definition** to **Pipeline script from SCM** using this repository URL.
3. Update the recipient email address in the `emailext` blocks and trigger **Build Now**.
