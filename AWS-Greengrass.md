## Getting Started

### Prerequisites
1. An active AWS subscription with Greengrass
2. Set up the Raspberry Pi and environment using the following guide for AWS Greengrass : [Instructions](https://docs.aws.amazon.com/greengrass/latest/developerguide/setup-filter.rpi.html)
3. Complete these instructions to create the required directories on the Raspberry Pi: (https://github.com/akaanirban/edgebench_dev/wiki/Edge-Folder-Setup)
4. Install python3 on your Raspberry Pi, then install the following dependencies by running the following commands:

   - `pip3 install pyyaml`
   - `pip3 install pandas`. Note: For some reason, `pandas` takes an EXTREMELY long time to install on Raspberry Pi. Just allow it to continue and it will eventually finish successfully.
   - `pip3 install boto`
   - `pip3 install boto3`
   - `pip3 install tqdm`
   - `pip3 install git+https://github.com/akaanirban/greengo.git`

5. [Install](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html) and [configure]( https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html) AWS CLI on the Raspberry Pi. Use `json` as the default output format.

6. Clone the edgebench repository to the Raspberry Pi. Open the edgebench/Edge_Pipelines/AWS/config.sh file and replace the value of `pass=` with the password of the Raspberry Pi. Leave the value of `ip=` blank (EdgeBench's scripts will fill it in automatically when needed). Save, but do not run the script. 

7. In a terminal, type `python3 initial_setup.py` to do the first preliminary setup of the AWS IAM Roles needed for EdgeBench to work properly with Greengrass. 


### Deploy a Greengrass Module to a ARM Device

1. Go to the `edgebench/Edge_pipelines/AWS/` folder on the Raspberry Pi.

2. Choose the correct yaml configuration file for the application you wish to run.
      - To run the Scalar application, rename `scalar.yaml` to `greengo.yaml`. (Note: by default, Scalar will generate 200 different messages; if you wish to change this value, open the yaml file and change the value of `TOTAL_MESSAGES` in the `environment` and `Variables` subsections of the file (under the `Lambdas` section)).

      - To run the Image application, rename `image.yaml` to `greengo.yaml`. Place the image files in `/home/pi/Pictures/Samples`. Sample image files which you can use are located in the `edgebench/InputData/Image` folder.
      - To run the Audio application, rename `audio.yaml` to `greengo.yaml`. Place the image files in `/home/pi/Music/Audiofiles`. Sample audio files which you can use are located in the `edgebench/InputData/Audio`  folder.
      - To run the Facedetect application, rename `facedetect.yaml` to `greengo.yaml`. Place the image files in `/home/pi/Pictures/Samples`. Sample image files which you can use are located in the `edgebench/InputData/Image` folder.

      - To run the Thumbnail application, rename `thumbnail.yaml` to `greengo.yaml`. Place the image files in `/home/pi/Pictures/Samples`. Sample image files which you can use are located in the `edgebench/InputData/Image` folder. 

3. (Optional, unless you're using more than one Raspberry Pi) Open the greengo.yaml file and choose a Group name and Core name at the top, or leave them set to the default value (the default value is `edgebench`). The group name and core name must be the same for EdgeBench to run properly. Please note that, due to limitations in greengo (the program which powers EdgeBench's Greengrass setup), each Raspberry Pi must have its own unique group/core name (or else they will interfere with each other and cause errors).

4. Open `config.py` in a text/code editor and uncomment the lines for the function you wish to run as described in config.py.

5. In a terminal, run the following command:

    ```
	python3 getBenchmarks.py
	```

    The script will then deploy and run your function, upload results to AWS, and save the benchmark data to `results.csv`.

If you wish to monitor CPU and memory utilization while the function is running, open another terminal window and run the command `top`.

6. If you want the script to cleanup at the end by removing the lambda function, buckets, topic rules, subscriptions, etc. that were created in the process of running the benchmarks, enter "y" when prompted. If unsure, enter "n".

Special note for Thumbnail-Pipeline: Thumbnail-Pipeline works differently than the other pipelines. Instead of sending the results to AWS IoT where they get routed to the S3 bucket via a Topic Rule, Greengrass will upload the results straight to the S3 bucket from the local device. (This must be done since an image file cannot be easily routed into the S3 bucket using the normal AWS IoT/Topic Rule approach). Due to this difference, the value for T2 for Thumbnail-Pipeline will always be N/A, since the message is never en-queued in the IoT Hub.

### Troubleshooting
If the Greengrass deployment somehow becomes damaged (due to the script being interrupted by a power failure, for instance) and the script becomes stuck/stops functioning properly, run the `reset.sh` script found in the `Benchmarks/Edge/AWS/` folder and then try again. 

Occasionally, the ssh settings of the pi may somehow become reset, and EdgeBench may no longer be able to ssh into the pi (which can cause issues with new Greengrass groups). Run `ssh pi@ip` where ip is the IP address of your pi, and verify that you can successfully ssh into the pi (sometimes this alone resets the ssh configuration and causes it to work again). Then, run the reset script (described above) and try running EdgeBench again. 