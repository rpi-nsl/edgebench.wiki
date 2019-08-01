The Data_upload_download folder contains scripts for manually uploading data to AWS or Azure and downloading the benchmark data.

Note: This does not apply to the Thumbnail-Pipeline for AWS (which is a special case where the thumbnails are uploaded to S3 instead of JSONs).

### Fileuploader.py uploads files to either S3 or Azure
#### Usage for UPLOADING:
1. For Azure:
```
>> from Fileuploader import FileUploader
>> uploader_aws = FileUploader(application='<name of application>', platform='azure', stats_folder='./', azure_storage_account_name="<azure storage account name>", azure_storage_account_key="<azure storage account key>", bucket_name="<name of bucket to upload to>")
>> uploader_azure.batch_upload_files(folder_path="<FILEPATH TO FOLDER CONTAINING DATA TO UPLOAD>", sleep=<DELAY BETWEEN UPLOADS IN SECONDS>) #uploads the whole folder. 
>> uploader_azure.upload_file(file_path="<full_file_path>") # to upload files
>> uploader_azure.upload_file(json_payload=json.dumps(<something>)) # to upload json payload but the application must be `scalar`
```

2. For AWS:

```
>> from Fileuploader import FileUploader
>> uploader_aws = FileUploader(application='<name of application in Lambda Management Console>', platform='aws', stats_folder='./', aws_access_key_id="<secret_id>", aws_secret_access_key="<secret_key>", bucket_name="<name of bucket to upload to>")
>> uploader_aws.batch_upload_files(folder_path="<filepath to folder containing files to upload>", sleep=<delay between uploads in seconds>) #uploads the whole folder. 
>> uploader_aws.upload_file(file_path="<full_file_path>") # to upload files
>> uploader_aws.upload_file(json_payload=json.dumps(<something>)) # to upload json payload but the application must be `scalar`
```

---
### Fetchfromblobstorage.py fetches results from blob storage and returns results as pandas dataframes. Meant for fetching results in cloud function executions. Works in both AWS and Azure.
1. For Azure:
    - For fetching **uploaded** file details:
    ```
    >> from Fetchfromblbostorage import BlobDetailsFetcher
    >> downloader_azure = BlobDetailsFetcher(application='audio', platform='azure', stats_folder='./', azure_storage_account_name="<azure storage account name>", azure_storage_account_key="<azure storage account key>")
    >> contents = downloader_azure.get_all_blob_contents_from_uploads(bucket_name='<bucket name to fetch from>')

    ```

    - For fetching **result json** file details:
    ```
    >> from Fetchfromblbostorage import BlobDetailsFetcher    
    >> downloader_azure = BlobDetailsFetcher(application='<name of application>', platform='azure', stats_folder='./', azure_storage_account_name="<azure storage account name>", azure_storage_account_key="<azure storage account key>")
    >> contents = downloader_azure.get_all_blob_contents_from_results(bucket_name='<bucket name to fetch from>', azure_folder_filter="output")

    ```
    `azure_folder_filter` can be used a a filter to prevent looking or fetching files or blobs from specific 'folders' in the Azure container. Since the name of the blob files in Azure Blob storage are the full path names, hence we can exclude pulling results from the files filtered by the `azure_folder_filter`. So if the name of the blob / file contains `azure_folder_filter` then pull it otherwise not. Its like a selection filter.

2. For AWS:
    - For fetching **uploaded** file details:
    ```
    >> from Fetchfromblobstorage import BlobDetailsFetcher    
    >> downloader_aws = BlobDetailsFetcher(application='<name of application>', platform='aws', stats_folder='./')
    >> all_objects_aws = downloader_aws.get_all_blob_contents_from_uploads(<name of bucket to fetch from>)

    ```

    - For fetching **result json** file details:
    ```
    >> from Fetchfromblobstorage import BlobDetailsFetcher    
    >> downloader_aws = BlobDetailsFetcher(application='<name of application>', platform='aws', stats_folder='./')
    >> all_objects_aws = downloader_aws.get_all_blob_contents_from_results('<name of bucket to fetch from>')

    ```

### N.B. The code pulls the stuff from cloud storage, so can be modified pull everything at once and store them locally.
### Right now, the downloader for results does not download Azure IoT edge json results from Azure Blob Storage. For Azure IoT Edge, each blob contains multiple json payload. For the time being the code handles one json payload per blob. __NEED TO MODIFY__
