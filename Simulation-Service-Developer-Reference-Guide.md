
# Contents

SSH into a VM

  1. [Reset the username and password for The VMSS deploymnet](#1-set-username-and-password-for-vm)

  1. [Upgrade VM instances](#2-upgrade-vm-instances)
 
  1. [Obtain IP address of VM instanace](#3-obtain-vm-IP)

  1. [SSH into a VM](#4-ssh-in-to-VM)

[Viewing Logs](#viewing-logs)

  1. [How to view logs](#how-to-view-logs)

  1. [Copying log files to another machine](#copying-log-files-to-another-machine)

  1. [Changing the log level](#changing-the-log-level)

[Viewing simulated data](#viewing-simulated-data)

1. [Viewing message throughput and connected devices in the Azure Portal](#viewing-message-throughput-and-connected-devices-in-the-azure-portal)

1. [Viewing simulated data using Remote Monitoring V2](#viewing-simulated-data-using-remote-monitoring-v2)

# [Obtaining Simulation Logs](#accessing-vms)
Device Simulation is comprised of a set of microservices running inside Docker containers. Each microservice writes its logs inside its container. Logs for individual microservices are obtained by establishing an SSH connection to a Device Simulation container (running in a virtual machine on Azure), exporting the logs, then finally transferring the logs to your local machine for analysis). The steps below describe to to accomplish this.

## 1. Set username and password for VM

In order to access the VM, you will need to set a username and password for your VM.

* Go to `Azure portal > [your resource group] > Virtual machine scale set > reset password`.
 ![image](https://user-images.githubusercontent.com/5828480/68057289-b0142800-fcb2-11e9-8ac5-10193d0ad0ed.png)
* Enter a new username and password.
* Hit Save

## 2. [Upgrade & reimage VM instances](#upgrade-vm-instances)
* After resetting the VM username and password, VM instances will not reflect this change until they are upgraded to the latest model and reimaged. When re-imaging the VMs, all logs will be lost. To obtain useful logs the error you're encountering will need to be reproduced after reimaging the VM instances.
* Go to `Azure portal > [your resource group] > Virtual machine scale set > Instances`.
![image](https://user-images.githubusercontent.com/5828480/68060946-c674b080-fcbf-11e9-85f9-1f57a0111666.png)
* Select any VM instances and hit `Upgrade`.
* After the VM instances have been upgraded, select `reimage`.

## 3. [Obtain VM IP address](#obtain-vm-IP)
* After the VM-upgrade process has completed, navigate to `Azure portal > [your resource group] > Virtual machine scale set > Instances
* Select a VM instance to connect to
* Note/copy the `Public IP address`
  * You can also select "Connect" from your VM's portal page which will display connection information.

## 4. [SSH into a VM](#ssh-in-to-VM)

* Sign into a VM.
  * Open a bash window.
    * If using Windows Command Prompt, you can enable bash with the instructions [here](https://docs.microsoft.com/windows/wsl/install-win10)
  * To sign into a VM using bash, use the new username (from above) followed by the IP address of the VM and enter the new sign in credentials.

  ```bash
  ssh myusername@12.34.567.890
  ```

# Viewing Logs

## How to view logs

1. Open a bash window.

1. [SSH into your VM](#accessing-vms)

1. Navigate to the `/app` folder
    ```bash
    cd /app
    ```
1. Run the logs.sh script.
    ```bash
    sudo ./logs.sh
    ```

1. This will show you the real-time log output of all running services.

## Copying log files to another machine

1. Open a bash terminal.
1. SSH into the VM using the instructions above in [SSH into a VM](#ssh-into-a-vm)
1. Obtain root account access: `sudo su`
1. Find your container name or id with `docker ps`.
1. Obtain the container ID for the microservice that you would like the logs of (most of the time, this will be the device-simulation-dotnet container:
![image](https://user-images.githubusercontent.com/5828480/68061414-fb820280-fcc1-11e9-829d-f6cc9bd3f13c.png)

1. Write the logs for a container to disk:
    ```bash
    docker logs <containerid> >& simlog.log
    ```
1. Ensure the log data is present:
    ```bash
    sudo nano container.log
    ```
1. Open a second bash terminal on your local machine.
1. Copy the file local:
    ```bash
    scp <username>@<vm ip>:container.log c:/temp/container.log
    ```

## Changing the log level

1. Open a bash terminal.
2. SSH into the VM using the instructions above in [SSH into a VM](#ssh-into-a-vm)
3. Navigate to the `/app` folder and edit the environment variables file.
    ```bash
    cd /app
    sudo nano env-vars
    ```
4. Add the following line to the environment variables file. Supported values are ["Debug", "Info", "Warn", "Error"].
  ```bash
  export PCS_LOG_LEVEL="[your log level choice]"
  ```
5. Press control+X to exit and save the file
6. Restart the service with the new log level with:
  ```bash
  sudo ./start.sh
  ```

# Viewing simulated data

## Viewing message throughput and connected devices in the Azure Portal

1. Go to `Azure portal > [your resource group] > IotHub > Metrics`.
1. Select the values that you'd like to view. For example, connected devices, messages sent, etc...
1. If you just started your simulation you may need to wait a few minutes for the devices to show up in the portal.

    ![image](https://user-images.githubusercontent.com/3317135/33967403-386af148-e018-11e7-846a-d0f064eee76b.png)

## Viewing simulated data using Remote Monitoring V2

If you have a [Remote Monitoring V2](https://github.com/Azure/azure-iot-pcs-remote-monitoring-dotnet) deployment, you can
enter the hub connection string for the hub from the Remote Monitoring deployment instead of the one deployed with Device Simulation.

Using an RMv2 Hub works well and allows you to see the data show up in the RMv2 dashboard.