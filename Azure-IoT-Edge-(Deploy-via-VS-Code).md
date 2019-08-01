Deploy Azure pipelines through `VScode`. Refer to this page as to how this can be done [Deploy Azure IoT Edge Modules from VSCode](https://docs.microsoft.com/en-us/azure/iot-edge/how-to-deploy-modules-vscode) and install the software from [here](https://marketplace.visualstudio.com/items?itemName=vsciot-vscode.azure-iot-edge). One caveat is for arm32v7 processors, you cannot build it on the x86 machine unless you have the qemu hack. Check the [Hypriot](https://blog.hypriot.com/post/setup-simple-ci-pipeline-for-arm-images/) page as how to enable `qemu` for building arm images on x86. 
        
- Azure amd64 images can be easily build and deployed to the device from the VSCode. 
- Also, there is another way you can deploy stuff wherever you want [Look Here for Details](https://docs.microsoft.com/en-us/azure/iot-edge/how-to-deploy-modules-cli):
    * Compile and push the Docker images separately. They are all at this moment in `anirbandas/edgebench:*` `dockerhub` repository with all arm32v7 and amd64 tags.
    * Create a deployment manifest. Copy the one from what VSCode generates from previous method.
    * Use Azure cli to directly deploy to device using the deployment manifest
                ```
                az iot edge set-modules --device-id [device id] --hub-name [hub name] --content [file path]
                ```

**DONE** !