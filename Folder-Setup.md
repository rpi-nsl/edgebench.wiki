Create the folders in the remote edge device with ssh capability by specifying the required folders in the `yaml` file in `Scripts/config.yaml`. 

**NOTE:** The utility uses `sshpass` package in Debian systems. Install it using:
```
$ sudo apt-get install sshpass
```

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
    actualpath: /home/pi/Pictures/Samples1
    mountpath: /home/pi/Pictures/mountedDirectory1

  - name: musicdirectory
    actualpath: /home/pi/Music/Audiofiles1
    mountpath: /home/pi/Music/mountedDirectory1

  - name: statsdirectoryAWS
    actualpath: /home/pi/AWS/Statistics1
    mountpath: /home/pi/AWS/mountedStatistics1
  
  - name: statsdirectoryAzure
    actualpath: /home/pi/Azure/Statistics1
    mountpath: /home/pi/Azure/mountedStatistics1
```

Use the following script to remote creating the above directories:
```
$./Scripts/remote_directory_setup.sh create_directories
```
Use the following script to remote delete the diectories:
```
$./Scripts/remote_directory_setup.sh delete_directories
```
