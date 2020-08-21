# Step-by-Step Guide to configure Desktop Automation Service
1. Install Desktop Automation Service on a Windows Machine  
*You can build and test Desktop Robots on the same machine as the Designer, but you will need to use [Bundle](https://docshield.kofax.com/RPA/en_US/11.0.0_qrvv5i5e1a/help/kap_help/designstudio/c_bundlestep.html?h=Bundle) steps to handle volatile actions. 
1. Start Desktop Automation Service. 
1. Drag the DAS icon from the **hidden icons** on the TaskBar to next to the clock so that you can always see it.  
![image](https://user-images.githubusercontent.com/47416964/90890949-31ac8200-e3bb-11ea-91b2-4318639ecfa8.png)   
![image](https://user-images.githubusercontent.com/47416964/90891001-4c7ef680-e3bb-11ea-8356-76b059be094e.png) 
    * The icon is **gray** when not running nor connected to Management Console.
    * It is **blue** when connected to the Management Console
    * It is **blue** and has a **black lock** when a robot is using the Desktop.
1. Right-click on DAS to configure it.
    * The **hostname** is the IP address that DAS gives to MC so that a Robot can find DAS.  
*Make sure you can successfully **ping hostname** from the Robot machine.*  
    * Make sure that the Firewall on DAS allows the Robot to access the Command port of 49998 and the Stream port of 49999. 
    *You can type **Test-NetConnection hostname -Port 49998** in Windows Powershell. This will take a few seconds and then return **true** if it can find the DAS Command Port.*
1. Make sure that the path to Management Console is correct. It will be **http://localhost:50080/** if DAS is on the same machine as MC and you have not installed Tomcat.  If you have installed Kofax RPA on Tomcat the address will be http://$RPAServer$:8080/ManagementConsole/
1. Add username and password to connect to Management Console if you have enabled user management there. This user should have the project role of **DAS Client User**

