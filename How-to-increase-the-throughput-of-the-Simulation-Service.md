Following are instructions on how to change the message per second limit for the service.  These should be used with care as following this guide could lead to the IoT Hub throttling the service.  To prevent throttling you should add more Units to your IoT Hub or change the SKU; e.g. from an S2 level to an S3 level to match the parameters you set.

Please read the following guide for background on IoT Hub throttling:
https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-devguide-quotas-throttling

# Instructions

1.	Resize IoT Hub:  
a.	Open the Azure portal, go to the Resource Group containing the resources created   
b.	Change IoT Hub SKU from S2 to S3  
c.	You might also want to increase the VM size, from 4 cores to 8 cores or more (you can do this later if you don’t reach the desired throughput)  
2.	Customize configuration:   
a.	SSH into the VM  
b.	Create a custom configuration file  
i.	`sudo nano /app/device-simulation-appsettings.ini`  
ii.	Copy the content of https://github.com/Azure/device-simulation-dotnet/blob/master/WebService/appsettings.ini into this file  
iii.	Change lines 67-97 with IoT Hub S3 limits (see comments)  
iv.	Save (CTRL+X)  
c.	Edit Docker Compose file:  
i.	`sudo nano /app/docker-compose.yml`  
ii.	Uncomment lines 56-57, so that Docker Compose will use the custom configuration file  
iii.	Save (CTRL+X)  
3.	Restart the microservices:     
a.	`sudo /app/start.sh`   
 
