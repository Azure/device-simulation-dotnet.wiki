
# Contents

[SSH into a VM](#ssh-into-a-vm)

  1. [Enable SSH in the Network Security Group](#1-enable-ssh-in-the-network-security-group)

  1. [Set username and password for VM](#2-set-username-and-password-for-vm)

  1. [SSH into a VM](#3-ssh-into-a-vm)

[Viewing Logs](#viewing-logs)

  1. [How to view logs](#how-to-view-logs)

  1. [Copying log files to another machine](#copying-log-files-to-another-machine)

  1. [Changing the log level](#changing-the-log-level)

[Viewing simulated data](#viewing-simulated-data)

1. [Viewing message throughput and connected devices in the Azure Portal](#viewing-message-throughput-and-connected-devices-in-the-azure-portal)

1. [Viewing simulated data using Remote Monitoring V2](#viewing-simulated-data-using-remote-monitoring-v2)

# Accessing the VM

## 1. Enable SSH in the Network Security Group

* Go to `Azure portal > [your resource group] > Network Security Group > Inbound security rules`.
* Select "SSH"
* Change action to "Allow" and save.

## 2. Set username and password for VM

In order to access the VM, you will need to set a username and password for your VM.

* Go to `Azure portal > [your resource group] > Virtual Machine > reset password`.
 ![image](https://user-images.githubusercontent.com/3317135/32684142-b2f017ba-c635-11e7-8982-655f555ab688.png)
* Enter a new username and password.

## 3. SSH into a VM

* Find your VM's IP address from the Azure Portal.
  * Go to `Azure portal > [your resource group] > Virtual Machine > Overview`. The address will be listed in the top panel.
  * You can also select "Connect" from your VM's portal page which will display your ssh command.

* Sign into a VM.
  * Open a bash window.
    * If using Windows Command Prompt, you can enable bash with the instructions [here](https://docs.microsoft.com/windows/wsl/install-win10)
  * To sign into a VM using bash, use your username (from above) followed by the IP address of the VM and enter your sign in credentials.

  ```bash
  ssh myusername@12.34.567.890
  ```

# Viewing Logs

## How to view logs

1. Open a bash window.

1. [SSH into your VM](#ssh-into-a-vm)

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
1. Find your container name or id with `docker ps`.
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