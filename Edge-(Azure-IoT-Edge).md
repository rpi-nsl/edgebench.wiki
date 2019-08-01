## Getting Started

### Prerequisites
This requires an active Microsoft Azure Subscription in Regions which support Azure IoT Edge.

#### Building an image in ARM device
0. Make sure that Docker is installed in the Raspberry Pi in which you want to build the images.
1. Copy the required folder from `edgebench/Edge_pipelines/Azure/` to the Raspberry Pi. For example the `Audio-Pipeline`
    ```
    $ scp -r edgebench/Edge_pipelines/Azure/Audio-Pipeline pi@<pi-ip-address>:/home/pi/Downloads
    ```
2. Build and push the images (Example for Audio-Pipeline): 
    ```
    $ cd ~/Downloads/Audio-Pipeline
    $ docker build -t dockeruser:dockerrepo:audiotospeech -f Dockerfile.arm32v7 $(pwd)
    $ docker push dockeruser:dockerrepo:audiotospeech
    ```
3. Use these docker images in the next step

---
### Deploy an IoT Edge Module to a ARM Device
1. Add `azure-cli-iot-ext` in the cloud shell in Azure. [Instructions](https://docs.microsoft.com/en-us/azure/iot-edge/quickstart-linux#open-azure-cloud-shell)

2. [Create](https://docs.microsoft.com/en-us/azure/iot-edge/quickstart-linux#prerequisites) a group resource. 

3. [Create and Register a IoT Edge Device](https://docs.microsoft.com/en-us/azure/iot-edge/quickstart-linux#create-an-iot-hub) throught the Azure Cli.  

4. Install the Azure IoT Edge Runtime on the Raspberry Pi using the following [Instructions](https://docs.microsoft.com/en-us/azure/iot-edge/how-to-install-iot-edge-linux-arm)

5. You can verify that the edge runtime is running by:
    ```
    sudo systemctl status iotedge
    ```
    [[https://raw.githubusercontent.com/wiki/akaanirban/edgebench/images/iotedgestatus.png]]

6. To see the modules running in your device you can check 
`docker ps` or `sudo iotedge list`. To view logs you can do `journalctl -u iotedge` or for any specific module `docker logs -f <module-container-name>`

7. [**Create the route to send the results from Edge device to specific Azure BLob Storage**](https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-devguide-endpoints). 
    - Create a custom Endpoint (Azure blob storage) where wll messages will be redirected. 
        - **Endpoint Type** - Azure Storage Container
        - Select the Azure storage container where the results will be stored.       
        - **Batch Frequency** - 60s
        - **Blob file name format** - The default, or you can edit it to put results in a specific folder name of choice.
        - Save/Okay
    [[https://raw.githubusercontent.com/wiki/akaanirban/edgebench/images/azure-edge-endpoint.JPG]]
    - Create a `Route` or decision rule which redirects the incoming messages from the edge devices to the custom endpoint.
        - **Data Source** - Device Messages
        - **Endpoint** - The custom endpoint created in previous step
        - **Query String** - True
        - Leave the rest as Default options
        - Save
    [[https://raw.githubusercontent.com/wiki/akaanirban/edgebench/images/azure-edge-route.JPG]]

    Now that the route and endpoints are configured, the messages send from the edge device will be batched into **60s** intervals and put into Azure blob files specified by the custom endpoints. We will now move to Deployment of the Edge Modules.

8. **Deploy 1 module at a time** using the [default Azure IoT Edge instructions](https://docs.microsoft.com/en-us/azure/iot-edge/quickstart-linux#deploy-a-module) with the following changes:
    - In `Container Create Options` paste the following for mounting the required host folders inside the docker container:
        * Audio Pipeline:
            ```json
                {
                "HostConfig": {
                    "Mounts": [
                        {
                            "Type": "bind",
                            "Source": "/home/pi/Music/Audiofiles",
                            "Target": "/home/moduleuser/Music"
                        },
                        {
                            "Type": "bind",
                            "Source": "/home/pi/Azure/Statistics",
                            "Target": "/home/moduleuser/Statistics"
                        }
                        ]
                    }
                }
            ```
        * Image Pipeline:
            ```json
                {
                "HostConfig": {
                    "Mounts": [
                        {
                            "Type": "bind",
                            "Source": "/home/pi/Pictures/Samples",
                            "Target": "/home/moduleuser/Images"
                        },
                        {
                            "Type": "bind",
                            "Source": "/home/pi/Azure/Statistics",
                            "Target": "/home/moduleuser/Statistics"
                        }
                        ]
                    }
                }
            ```
        * Scalar Pipeline:
            ```json
                {
                "HostConfig": {
                    "Mounts": [
                        {
                            "Type": "bind",
                            "Source": "/home/pi/Azure/Statistics",
                            "Target": "/home/moduleuser/Statistics"
                        }
                        ]
                    }
                }
            ```
        For Scalar Pipeline also enter the Environment Variable as follows:

    [[https://raw.githubusercontent.com/wiki/akaanirban/edgebench/images/scalar-environment.png]] 

        for specifying the amount of `SLEEP` between each message and the total number of messages to be send by `COUNT`.
    - In the `Specify Routes` enter the following:
        ```json
        {
            "routes": {
                "route": "FROM /messages/* INTO $upstream"
            }
        }
        ```
        This means that messages from all modules will go to the IoT Hub endpoint. Only messages from specific modules can be send to cloud by confiduring the route as follows:
        * Audio Pipeline:
            ```json
            {
                "routes": {
                    "route": "FROM /messages/modules/<audio-module-name>/outputs/audiopipeline INTO $upstream"
                }
            }
            ```
        * Image Pipeline:
            ```json
            {
                "routes": {
                    "route": "FROM /messages/modules/<image-module-name>/outputs/imagepipeline INTO $upstream"
                }
            }
            ```
        * Scalar Pipeline:
            ```json
            {
                "routes": {
                    "route": "FROM /messages/modules/<scalar-module-name>/outputs/scalarpipeline INTO $upstream"
                }
            }
            ```

9. On Deployment of a module, check `docker logs -f edgeHub` to see if the paths and TLS encryptions are made. Then use `docker logs -f <module-name>` to check the message/result sending status of the module. By default, each module waits 60 + 5 seconds for the `edgeHub` module to fully initialise. 

10. Do  
    ```
        $docker logs -f <module-name>
    ```
    when, the result is :
    [[https://raw.githubusercontent.com/wiki/akaanirban/edgebench/images/azure-module-finish.png]]

    this means that the module has **finished performing the computation**.

11. The local statistics file will be in folder `/home/pi/Azure/Statistics` in *.csv* format.


