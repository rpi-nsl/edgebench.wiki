## Getting Started
---

### Prerequisites
1. **Before doing anything** ,first we need to set up the Raspberry Pi for both Greengrass and Azure IoT Edge. This needs `ssh` to be in the Raspberry Pi . We then create the required folders using the following these [instructions](https://github.com/akaanirban/edgebench/wiki/Folder-Setup)

### Notes
1. All folders contain all the files needed to be deployed, without need of any change.
2. The folders for `Lambda` functions can be zipped and deployed. The contents of the folders for Azure IoT Edge Docker containers has all the Dockerfile and the necessary user code for deployment in a container.
3. The Docker images need to be built in a `armhf32-v7` device: Raspberry Pi 3B+ before using them.

## Deployment for Edge Pipelines
---

* **Deployment in Greengrass**
The following is the architectural diagram for a Greengrass Edge Pipeline:
[[images/AWS_greengrass_architecture.jpg]]

For detailed instruction for Deployment follow these [**Greengrass Instructions**](https://github.com/akaanirban/edgebench/wiki/Greengrass)

* **Deployment in Azure IoT Edge**
The following is the architectural diagram for a Azure IoT Edge Pipeline:
[[images/Azure_iotedge_architecture.jpg]]

For detailed instruction for Deployment follow these [**Azure IoT Edge Instructions**](https://github.com/akaanirban/edgebench/wiki/Azure-IoT-Edge)

---
## Deployment for Cloud Pipelines
---

The following is the architectural diagram for a standard Cloud Pipeline:
[[images/general_cloud_diagram.jpg]]

* **Deployment in AWS Lambda**
For detailed instruction for Deployment follow the [**AWS Lambda Instructions**](https://github.com/akaanirban/edgebench/wiki/Cloud-Lambda)

* **Deployment in Azure Function Service**
For detailed instruction for Deployment follow the [**Azure Functions Instructions**](https://github.com/akaanirban/edgebench/wiki/Cloud-Azure-Functions)


