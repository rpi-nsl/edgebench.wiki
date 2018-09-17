## Getting Started

### Prerequisites
This requires an active Microsoft Azure Subscription with access to Azure functions and Azure Blob Storage. This requires setting up the Azure Functions environment.
1. Follow [How to set up a Python environment on Azure App Service](https://docs.microsoft.com/en-us/visualstudio/python/managing-python-on-azure-app-service?view=vs-2017) to first setup the Python 2.7 environment.
2. [Configure the FastCGI handler](https://docs.microsoft.com/en-us/visualstudio/python/managing-python-on-azure-app-service?view=vs-2017#configure-the-fastcgi-handler) so that your code may use the Python version just installed as the handler. Optionally take a look at [Python Modules in Azure Functions](http://www.get-vm.com/blog/2018/04/11/python-modules-azure-functions/) for more guidance.
3. Now it is time for [installing packages](https://docs.microsoft.com/en-us/visualstudio/python/managing-python-on-azure-app-service?view=vs-2017#install-packages)
4. In KUDU Console, install the followings:
    ```bash
    cd D:\home\Python27> 
    python.exe -m pip install numpy
    python.exe -m pip install pocketsphinx
    python.exe -m pip install mxnet==0.11.0
    python.exe -m pip install opencv-python
    ```
    This will set up the external libaries needed for running the functions for audio to text and image classification.
5. Double check if you are able to import these libraries in an Azure Function.

---
### Deploy the Lambda Function in the Cloud
[[images/general_cloud_diagram.jpg]]
This consists of two parts. A user code which executes locally on the user data and uploads audio/ images or scalar values as blob files in the Azure Blob Storage container. The second part consists of the Azure function which is triggered by the creation of the blob file by upload. The Azure function either does the image recognition or the audio to speech conversion or just reads the scalar files and write the results to another container.

#### Deployment Procedure:
1. Go in the folder `edgebench/Cloud_pipelines/Azure` and choose from `Audio-Pipeline`, `Image-Pipeline` or `Scalar-Pipeline`

2. 
    - Create **1** Azure Storage account with the following options for **Account kind** and **Replication**:
        [[images/azure-container.jpg]]
    - Create **2** containers inside the storage account.
        - The first one will be used to upload audio files or image files or scalar values as blob files which will trigger the Azure Function. 
        - The second  will be the container where the results will be stored from the Azure function.

6. **Azure function Creation**
    - After logging into Azure Portal, go to Create a Resource -> Function App -> Create. Use the previously created Storage Account for **Storage** option and **Hosting Plan** - Consumption Plan
        [[images/azure-function.JPG]]
    - In the Function App, select **+** in **Functions** tab to start creating a function. Select **Experimental Languages Support** as **Enabled** and select a **Queue trigger**. Select **Language** a Python and then **Create**. We will change the trigger into **Blob Trigger** once the function is created.
    - In the **Fucntion** **View Files** tab, delete the `run.py` and upload the contents from
        - `edgebench/Cloud_pipelines/Azure/Audio-Pipeline` for **Audio-Pipeline**
        - `edgebench/Cloud_pipelines/Azure/Image-Pipeline` for **Image-Pipeline**
        - `edgebench/Cloud_pipelines/Azure/Scalar-Pipeline` for **Scalar-Pipeline**
        using KUDU console.

    - In the **Integrate** option in the **Function**, 
        - TRIGGERS
            - Delete the **Azure Queue Storage trigger**
            - Add a **New Trigger** and select **Azure Blob Storage**
            - Keep the **Blob parameter name** `myBlob`
            - Make sure the **Storage account connection** points to the Storage Account you just created.
            - In the **Path** , input the specific container path where the image or audio files will be uploaded to trigger this Azure function. 
            - **SAVE**
        - OUTPUTS
            - Add a **New Output** and select **Azure Blob Storage**
            - Keep the **Blob parameter name** `outputBlob`
            - Make sure the **Storage account connection** points to the Storage Account you just created.
            - In the **Path** , input the specific container path where the results will be stored this Azure function, along with a random-guid file name `<results-container>/{rand-guid}`. This is because, in Python environment bindings, the name of the blob file whose creation triggered the function is not available. Hence we save the results with random ids. We trigger the functions with such delay so as to keep the results in sequential order.
            - **SAVE**
    - Verify that on trigger, it is the `run.py` file you just uploaded will run.
    - **SAVE** the function.

7. After the Azure Function creation with the Azure Blob storage correctly configured is done, go to `edgebench/Scripts/ScriptsForCloudUpload/Azure/`. Use different scripts for different pipelines
    - For Audio Pipeline - use `send_audio_to_azure_blob.py`
    - For Image Pipeline - use `send_image_to_azure_blob.py`
    - For Scalar Pipeline - use `send_scalar_to_azure_blob.py`
    
    In each of these three codes, update the 
    `block_blob_service = BlockBlobService(account_name='<name of the blob storage account>', account_key='< key1 for blob storage account>')` line with the correct `account_name` and `account_key` values for the code to be able to authenticate with Azure Services and upload the files in the specific container. Update the variable `container_name` to the container name in the storage account where the files will be uploaded.

    After all the required files are uploaded, the local statistics are stored in the folder `edgebench/Scripts/ScriptsForCloudUpload/Azure/` unless otherwise configured in the code itself.



