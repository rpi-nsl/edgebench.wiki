**This will create the required folders for both Greengrass and Azure Iot Edge**

# Prerequisites:
The utility uses `sshpass` package in Debian systems. Install it using:
```
$ sudo apt-get install sshpass
```

# How it works:
We will create the folders in the remote edge device with ssh capability by specifying the required folders in the `yaml` file in `Scripts/config.yaml`. 
The default folder structure which works now is: 
```yaml
# Device configurations
Devices:
  - name: <raspberrypi-hostname>
    ip: <raspberrypi-ip>
    password: <raspberrypi-password>

# Resource Directories for Remote ssh Build
GGDeviceDirectories:
  - name: imagedirectory
    actualpath: /home/pi/Pictures/Samples
    mountpath: /home/pi/Pictures/mountedDirectory

  - name: musicdirectory
    actualpath: /home/pi/Music/Audiofiles
    mountpath: /home/pi/Music/mountedDirectory

  - name: statsdirectoryAWS
    actualpath: /home/pi/AWS/Statistics
    mountpath: /home/pi/AWS/mountedStatistics
  
  - name: statsdirectoryAzure
    actualpath: /home/pi/Azure/Statistics
    mountpath: /home/pi/Azure/mountedStatistics
```

# Instructions: 

Use the following script to create the above directories:
```
$./Scripts/remote_directory_setup.sh create_directories
```

If you ever want to remove the directories for some reason, run:
```
$./Scripts/remote_directory_setup.sh delete_directories
```
