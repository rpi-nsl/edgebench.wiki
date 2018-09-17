## Getting Started

### Prerequisites
This requires an active AWS account with access to Lambda functions and S3

---
### Deploy the Lambda Function in the Cloud
[[images/general_cloud_diagram.jpg]]
This consists of two parts. A user code which executes locally on the user data and uploads audio/ images or scalar values as blob files in the S3 bucket. The second part consists of the Lambda function which is triggered by the creation of the blob file by upload. The Lambda function either does the image recognition or the audio to speech conversion or just reads the scalar files and write the results to another S3 bucket.

#### Deployment Procedure:
1. Go in the folder `edgebench/Cloud_pipelines/AWS` and choose from `Audio-Pipeline`, `Image-Pipeline` or `Scalar-Pipeline`

2. Edit the `config.json` file containing the following:
    ```json
    {
	    "AWS_CONFIG" : {
		    "aws_access_key_id" : "<your aws access key id>", 
		    "aws_secret_access_key" : "<your aws secret access key>", 
		    "region_name" : "<aws region name>"
	    }
    }
    ```
    This helps the function put the results in the specified S3 bucket.

3. **Zip** the contents of the folder into a zip-file for deployment.

4. Since the zip files will be large in size, we will use **Upload a file from Amazon S3** option while creating the Lambda function.

5. Create **two** S3 buckets. One for uploading the code zip file. The second bucket for storing the results from the pipelines. 

6. **Lambda Creation**
    - After logging into AWS console, go to Services -> Lambda -> Create function
    - In the **Designer** tab select **S3** as a trigger and select the Trigger bucket name and **Event Type** - **Object Created(All)** and then press **ADD**. For example:
        [[images/lambda-trigger.JPG]]
    - In **Function Code** tab
        - **Code Entry Type** - set Upload a file from Amazon S3
        - **Runtime** - set Python 2.7
        - **Handler** - 
            - set `audio_pipeline.lambda_handler` for Audio-Pipeline
            - set `image_pipeline.lambda_handler` for Image-Pipeline
            - set `scalar_pipeline.lambda_handler` for Scalar-Pipeline
    - In **Environment variables** tab
        - set key: `RESULTS_BUCKET`
        - set value: The S3 bucket where the results will be stored.
    - In **Basic Settings** tab
        - **Memory (MB)** - set 3008 MB
        - **Timeout** - set 1 min
    - In **Execution role** select an Existing role or create a new one having **Fulll S3 access**. This is needed while reading or writing to the S3 buckets.
    - Click on **Save** to save the Lambda function.
    - Optionally you can configure **Cloudwatch** for storing the logs of the Lambda functions

7. After the Lambda creation with the S3 buckets correctly configured is done, go to `edgebench/Cloud_pipelines/ScriptsForCloudUpload/AWS/`. Edit the `config.json` file:
    ```json
    {
        "AWS_CONFIG" : {
            "aws_access_key_id" : "<your aws access key id>", 
            "aws_secret_access_key" : "<your aws secret access key>", 
            "region_name" : "<aws region name>"
        },
        "FOLDER_PATH" : "<complete path for the folder from which to upload audio or image>",
        "IMAGE_BUCKET" : "nsl-central-object-dump08212018",
        "AUDIO_BUCKET" : "nsl-central-audio-dump08212018",
        "SCALAR_BUCKET" : "nsl-central-scalar-dump08302018"
    }
    ```
    The `FOLDER_PATH` will be different for Image-Pipeline and Audio-Pipeline, the rest will remain the same.
8. Use different scripts for different pipelines
    - For Audio Pipeline - use `send_audio_to_s3.py`
    - For Image Pipeline - use `send_image_to_s3.py`
    - For Scalar Pipeline - use `send_scalar_to_s3.py`
    
    After all the required files are uploaded, the local statistics are stored in the folder `edgebench/Cloud_pipelines/ScriptsForCloudUpload/AWS/` unless otherwise configured in the code itself.



