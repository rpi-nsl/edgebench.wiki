## Getting Started

### Prereqisite
This requires an active AWS subscription with Greengrass

### Deploy a Greengrass Module to a ARM Device
1. Set up the Raspberry Pi and environment using the following guide for AWS Greengrass : [Instructions](https://docs.aws.amazon.com/greengrass/latest/developerguide/module1.html)

2. Configure AWS IoT in the console : [Instructions](https://docs.aws.amazon.com/greengrass/latest/developerguide/gg-config.html)

3. Start AWS Greengrass Core software on the Raspberry Pi : [Instructions](https://docs.aws.amazon.com/greengrass/latest/developerguide/gg-device-start.html)

4. Create a Lambda function by *zipping* the contents of either folder `edgebench/Edge_pipelines/AWS/Audio-Pipeline`, `edgebench/Edge_pipelines/AWS/Image-Pipeline` or `edgebench/Edge_pipelines/AWS/Scalar-Pipeline` and using the deployment procedure mentioned in : [Instructions](https://docs.aws.amazon.com/greengrass/latest/developerguide/create-lambda.html) **from Step:6 onwards**.

5. Configure the Lambda Function for Greengrass: [Instructions](https://docs.aws.amazon.com/greengrass/latest/developerguide/config-lambda.html)
    - **Step 5.1:** In **Edit Configurations** at **STEP:6**
        - For **Memory Limit** - set 256 MB 
        - For **Timeout** - set to 30 seconds
        - For **Lambda lifecycle** - select **Make this function long-lived and keep it running indefinitely**.
    [[images/greengrass-lambda.JPG]]

    - **Step 5.2:** Follow rest of the setps till **Step:10** in the **Instructions**
    - **Step 5.3:** On the group configuration page, choose **Subscriptions**, and then choose **Add your first Subscription**.
        - In the **Select a source field**, choose **Select**. Then, on the **Lambdas** tab, choose **your lambda function** as the source.
        - For the **Select a target field**, choose **Select**. Then, on the **Service** tab, choose **IoT Cloud**, and then choose **Next**.
        - In the Optional topic filter field, type *greengrass/audio_pipeline* for Audio Pipeline, *greengrass/image_pipeline* for Image Pipeline and *greengrass/scalar_pipeline* for Scalar Pipeline respectively, then choose **Next** and the **Finish**.
        - The Subscriptions will look something like this:
    [[images/greengrass_subscription.JPG]]
        <!-- ![image](images\greengrass_subscription) -->

6. We need to set up a **Rule** to direct the incoming messages from Edge Device to S3 bucket.
    - Create a S3 bucket, example, `myS3bucket`. Each pipeline during each run will have a separate S3 bucket. This is because we get the time of result availibility from the creation time of each blob file, hence to preserve the creation time for each result, we use a separate S3 per pipeline per run.

    - Create a Rule with the following configurations. **\*\*DO NOT ALTER THE CONFIGURATIONS\*\*** Each pipeline will have a separate configuration:
        - **AUDIO PIPELINE**
            - **Rule query statement** - 2016-03-23
            - **Attribute** - `parse_time("yyyy-MM-dd'T'HH:mm:ss.SSSSSS", timestamp() ) as iothub_timestamp, topic() as mqtt_topic, audiofilename, audiotranslation, messagesendutctime`
            - **Topic filter** - `greengrass/audio_pipeline`
            - **Actions** - Store messages in an Amazon S3 bucket
                - Click on **Edit** , select ***S3 bucket** - `myS3bucket` or whatever bucket you created.
                - ***key** - `${audiofilename}.json`
                - ***IAM role name** - A **Role** which has full S3 access or **Create a new role**   

        - **IMAGE PIPELINE**
            - **Rule query statement** - 2016-03-23
            - **Attribute** - `parse_time("yyyy-MM-dd'T'HH:mm:ss.SSSSSS", timestamp() ) as iothub_timestamp, topic() as mqtt_topic, imagefilename, classification_4 as fifth_prediction, classification_3 as fourth_prediction , classification_2 as third_prediction , classification_1 as second_prediction, classification_0 as first_prediction, messagesendutctime`
            - **Topic filter** - `greengrass/image_pipeline`
            - **Actions** - Store messages in an Amazon S3 bucket
                - Click on **Edit** , select ***S3 bucket** - `myS3bucket` or whatever bucket you created.
                - ***key** - `${imagefilename}.json`
                - ***IAM role name** - A **Role** which has full S3 access or **Create a new role** 

        - **SCALAR PIPELINE**
            - **Rule query statement** - 2016-03-23
            - **Attribute** - `parse_time("yyyy-MM-dd'T'HH:mm:ss.SSSSSS", timestamp() ) as iothub_timestamp, topic() as mqtt_topic, machine.temperature as machine_temperature, machine.pressure as machine_pressure, ambient.temperature as ambient_temperature, ambient.humidity as ambient_humidity, messagesendutctime, messageid`
            - **Topic filter** - `greengrass/scalare_pipeline`
            - **Actions** - Store messages in an Amazon S3 bucket
                - Click on **Edit** , select ***S3 bucket** - `myS3bucket` or whatever bucket you created.
                - ***key** - `${messageid}.json`
                - ***IAM role name** - A **Role** which has full S3 access or **Create a new role**
    - Click on **Update** to update the Action configuration.
    - Click on **Create Rule** to create the required rule.


7. Deploy Cloud Configurations to an AWS Greengrass Core Device : [Instructions](https://docs.aws.amazon.com/greengrass/latest/developerguide/configs-core.html)

8. After deployment, you can check the logs from the Edge Device. 
    - `greengrass-root/ggc/var/log/crash.log` : Shows messages generated when an AWS Greengrass core crashes.
    - `greengrass-root/ggc/var/log/system/runtime.log` : Shows messages about which component failed.
    - `greengrass-root/ggc/var/log/system/` : Contains all logs from AWS Greengrass system components.
    - `greengrass-root/ggc/var/log/user/` : Contains all logs from user-defined Lambda functions. Check this folder to find error messages from your local Lambda functions.
    - **By default, `greengrass-root` is the `/greengrass` directory.**

9. After the Audio to Test or Image Recognition or Scalar Pipeline computation is completed, and this can be monitored from the logs in `greengrass-root/ggc/var/log/user/`, the local statistics file can be found in `/home/pi/AWS/Statistics` folder.






