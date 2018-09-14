# QuickStart

## Getting Started
---

### Prerequisites
1. **Before doing anything** ,first we need to set up the Raspberry Pi for both Greengrass and Azure IoT Edge. This needs `ssh` to be in the Raspberry Pi . We then create the required folders using the following these [instructions](https://github.com/akaanirban/edgebench/wiki/Folder-Setup)

### Notes
1. All folders contain all the files needed to be deployed, without need of any change.
2. The folders for `Lambda` functions can be zipped and deployed. The contents of the folders for Azure IoT Edge Docker containers has all the Dockerfile and the necessary user code for deployment in a container.
3. The Docker images need to be built in a `armhf32-v7` device: Raspberry Pi 3B+ before using them.

### Deployment for Edge Pipelines
---

#### Deployment in Greengrass
The following is the architectural diagram for a Greengrass Edge Pipeline:
[[images/AWS_greengrass_architecture.jpg]]

#### Deployment in Azure IoT Edge
The following is the architectural diagram for a Azure IoT Edge Pipeline:
[[images/Azure_iotedge_architecture.jpg]]


---
### Deployment for Cloud Pipelines
---

#### Deployment in AWS Lambda

#### Deployment in Azure Function Service 