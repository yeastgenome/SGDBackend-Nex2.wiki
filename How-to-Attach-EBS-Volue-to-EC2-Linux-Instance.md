## Steps

1. Open EC2 service
2. Check in the right panel and open Volumes
3. Right click on the volume and select attach volume option
4. Make sure the volume is in the same availability zone as your EBS volume
5. SSH into you instance and run couple of sanity tests to make sure everything is working

## Terminal Configurations

1. Check list of mounted volumes

   ``` $ lsblk ```

2. Create directory to mount attached volume to

   ``` mkdir /new_volume ```

3. Check if the attached volume has any data

   ``` $ sudo file -s /dev/name_of_attached_volume ```

4. Mount the volume

   ``` $ sudo mount /dev/name_of_attached_volume /new_volume ```

5. Check what space is available in the mounted volume

    ```
       $ cd /new_volume
       $ df -h .
    ``` 


