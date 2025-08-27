# End-to-End CI/CD Pipeline for a React App on Microsoft Azure

A complete, automated CI/CD pipeline using **Azure DevOps** to build and deploy a web application to **Azure Web Apps**. The project's source code is hosted in **Azure Repos**, showcasing a fully integrated Microsoft ecosystem for development and operations.

**Live Demo:** [YouTube Clone](ytclone-azdevops.azurewebsites.net)

[![Build Status](https://dev.azure.com/ct-practice2025/Youtube%20Clone/_apis/build/status%2FYoutube%20Clone?branchName=main)](https://dev.azure.com/ct-practice2025/Youtube%20Clone/_build/latest?definitionId=3&branchName=main)

> **Note:** The React-based YouTube clone application used in this project was developed by [Adrian Hajdin](https://github.com/adrianhajdin/project_youtube_clone). It serves as the application workload to demonstrate the underlying cloud infrastructure and automation pipeline.

---

## 🏛️ Cloud Architecture

The entire process, from code commit to a live application, is automated and contained within the Azure ecosystem. When a developer pushes code to the `main` branch on Azure Repos it triggers the Azure DevOps pipeline.

![service-principle.png](docs/architecture/service-principle.png)


![Architecture](docs/architecture/architecture.png)

The workflow is as follows:
1. **Code Commit**: A developer pushes code to the main branch of the **Azure Repos** Git repository.
2. **CI Trigger**: Being natively integrated, **Azure Pipelines** automatically detects the push and triggers the CI/CD pipeline defined in `azure-pipelines.yml`.
3. **Build Stage**: The pipeline agent checks out the code, installs dependencies, and runs the build script (`npm run build`) to create a production-ready artifact.
4. **Archive & Publish**: The build output is archived into a `.zip` file and published as a pipeline artifact.
5. **Deploy Stage**: A release job downloads the artifact and deploys it to the pre-configured Azure Web App service.
6. **Live App**: The new version of the application is now live and accessible to users.

![pipeline](docs/screenshots/successful%20build.png)

---

## 🚀 Core DevOps Concepts Used

* **Continuous Integration/Continuous Deployment (CI/CD)**: The entire build and deployment process is fully automated.
* **Integrated Source Control**: Using **Azure Repos** for Git hosting keeps the code, pipeline, and work items in one platform.
* **Pipeline as Code (PaC)**: The CI/CD pipeline is defined in `azure-pipelines.yml`, allowing it to be version-controlled, reviewed, and managed just like application code.
* **Cloud Services Management**: Deployment and configuration of Platform-as-a-Service (PaaS) offerings with Azure Web Apps.

---

## ⚙️ The CI/CD Pipeline (`azure-pipelines.yml`)

The pipeline is defined declaratively using YAML and consists of two primary stages:

### 1. Build Stage
* **Trigger**: Automatically runs on every push to the `main` branch.
* **Agent**: Uses a Microsoft-hosted `ubuntu-latest` agent.
* **Steps**:
    * `Npm@1 (install)`: Installs the required Node.js packages.
    * `Npm@1 (build)`: Executes the `npm run build` command to compile the React application.
    * `ArchiveFiles@2`: Zips the contents of the `/build` directory.
    * `PublishBuildArtifacts@1`: Uploads the zipped artifact (`drop`) for the Deploy stage to consume.

### 2. Deploy Stage
* **Environment**: Targets the `production` environment in Azure DevOps for traceability.
* **Strategy**: Uses a `runOnce` deployment strategy.
* **Steps**:
    * `AzureRmWebAppDeployment@4`: This is the key deployment task.
        * It securely connects to an Azure Subscription using a pre-configured **Service Connection**.
        * It downloads the `drop` artifact from the pipeline workspace.
        * It deploys the package to the specified Linux Azure Web App (`ytclone-azdevops`).