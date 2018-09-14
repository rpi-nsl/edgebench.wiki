## Getting Started
---

### Prerequisites
1. **Before doing anything** ,first we need to set up the Raspberry Pi for both Greengrass and Azure IoT Edge. This needs `ssh` to be setup in the Raspberry Pi . 

2. Create the required folders using the following these [instructions](https://github.com/akaanirban/edgebench/wiki/Folder-Setup)

3. Put the image files into `/home/pi/Pictures/Samples`

4. Covert audio files downloaded to specific wav format so that it is usable by Pocketsphinx, configuring the following script `./Scripts/convert_to_wav.py` . The converted audio files shold be put in folder `/home/pi/Music/Audiofiles` 

### Notes
1. Individual folders contain all the files needed for deployment on Raspberry Pi. No change is required.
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


