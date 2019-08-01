## Getting Started

### Prerequisites
1. An active AWS account with access to Lambda functions and S3
2. Install python3 on your system, then install the following dependencies using `pip3 install <library>`:

   - `pyyaml`
   - `pandas`
   - `boto`
   - `boto3`
   - `tqdm`
   - `magic` (only if you plan to use API Gateway - see step 2 in the Procedure below)
   - `aws_requests_auth` (only if you plan to use API Gateway - see step 2 in the Procedure below)


3. [Install](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html) and [configure]( https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html) AWS CLI. Use `json` as the default output format.

4. Install and set up `serverless` as described here: (https://serverless.com/framework/docs/providers/aws/guide/installation/)
---
### Deploy the Lambda Function in the Cloud
[[https://raw.githubusercontent.com/wiki/akaanirban/edgebench/images/general_cloud_diagram.jpg]]
This consists of two parts. A user code which executes locally on the user data and uploads audio/ images or scalar values as blob files in the S3 bucket. The second part consists of the Lambda function which is triggered by the creation of the blob file by upload. The Lambda function either does the image recognition or the audio to speech conversion or just reads the scalar files and write the results to another S3 bucket.

EdgeBench contains an automated script in `edgebench/Cloud_pipelines/AWS` for using AWS Lambda. getBenchmarks.py automatically takes a lambda function, deploys it to the cloud service, uploads sample files to run the function, collects the benchmark data, and compiles the data into a .CSV file, which can then be viewed and analyzed in a program like Excel. 

#### Procedure: 
0. Navigate to the `edgebench/Cloud_pipelines/AWS` folder.

1. Open `config.py` in a text/code editor and enter the correct configurations in the following fields at the top:

    * `data_folder`. In order to run the benchmarks, a folder with sample data must be uploaded to the cloud service. Specify the path to this folder here. 

	     * To deploy EdgeBench's Audio application, set this to `/edgebench/InputData/Audio` or a folder with your own WAV audio files.
	     * To deploy EdgeBench's Image, Facedetect, or Thumbnail application, set this to `/edgebench/InputData/Image` or a folder with your own JPEG image files.
	     * To deploy EdgeBench's Scalar application, set this to a folder which contains text files.

    * `function_folder`. Specify the full path to the folder containing the lambda function you wish to run. If using AWS, this folder must also contain the serverless.yml file. 
	     * To deploy EdgeBench's Audio application, set this to `./Audio-Pipeline`
	     * To deploy EdgeBench's Image application, set this to `./Image-Pipeline`
	     * To deploy EdgeBench's Scalar application, set this to `./Scalar-Pipeline`
	     * To deploy EdgeBench's Facedetect application, set this to `./Facedetect-Pipeline`
             * To deploy EdgeBench's Thumbnail application, set this to `./Thumbnail-Pipeline`

    * `upload_delay`. This is the delay in seconds that the program waits in between uploads. If unsure, set delay = 1.

    * `upload_delay`. This is how long the script waits (in seconds) for AWS to finish processing after the upload is complete. The default value, 60, should be sufficient for most cases. However, if you receive an error message stating that AWS did not have enough time to process the data, this value must be increased.

2. In a terminal, run one of the following commands:

    ```
	python3 getBenchmarks.py s3
	```

    The script will then deploy your function, upload the sample data, and save the benchmark results to `results.csv`.

    Note: when you run `python3 getBenchmarks.py s3`, EdgeBench uploads your data files directly to the S3 bucket via an S3 client. This is the default option. However, in real-world scenarios, devices will often instead upload to S3 buckets via an API Gateway (which is more secure in said real-world scenarios). Thus, to produce data that is more accurate to real-world conditions, EdgeBench also offers the option of uploading your data files to the S3 bucket via a restricted API Gateway. To run EdgeBench with the Gateway option, run 

    ```
	python3 getBenchmarks.py gateway
	```

3. If you want the script to cleanup at the end by removing the lambda function, buckets, etc. that were created in the process of running the benchmarks, enter "y" when prompted. If unsure, enter "n".