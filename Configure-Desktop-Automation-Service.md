# Step-by-Step Guide to configure Desktop Automation Service
## Configure Desktop Automation Service
1. Install Desktop Automation Service on a Windows Machine  
*You can build and test Desktop Robots on the same machine as the Designer, but you will need to use [Bundle](https://docshield.kofax.com/RPA/en_US/11.0.0_qrvv5i5e1a/help/kap_help/designstudio/c_bundlestep.html?h=Bundle) steps to handle volatile actions. [A Bundle Step video tutorial.](https://www.dropbox.com/s/najldsb027maje2/20181030%20Kofax%20RPA%2010.3.1%20Bundle%20Step%20%26%20AutoExecute.mp4?dl=0)* 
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
1. The Cluster is normally set to **Non Production**, or **Production**  
**the Cluster name is case sensitive!**
1. Add one or more **labels**. Labels are how DAS tells MC what things it can do. Either list application names, task names, department names. Some examples of labels are
    * **Windows10, Excel, SAP**   *This desktop can handle Excel, SAP or both.*
    * **Windows10, Adobe**    *This desktop can handle PDFs and default Windows applications like Internet Explorer and Wordpad.*
    * **Finance, Excel**     *This desktop can handle Excel and Finance applications.*  
*If the robot asks MC for labels **SAP, Excel** then the first DAS listed above will be assigned to the robot.*  
*It would also be a good idea to add the **SAP** and **Excel** as Tags in the main robot's properties (CTRL-R). This is how a MC admin can find all the robots that require SAP and Excel. Using labels and tags consistently enable your team to know what robots are using what applications and where those applications are available.*  
![image](https://user-images.githubusercontent.com/47416964/90893380-2b200980-e3bf-11ea-8397-0e92f91c8751.png)  
**WARNING**  
If you are connecting to the Desktop Machine via **Remote Desktop** , make sure that you **DO NOT MINIMIZE** the window, as this will prevent the Robot Designer seeing the Desktop. You must either leave the Desktop open in Remote Desktop, or close it.   
**TIP**. Install the free, open-source [Deskpins](https://efotinis.neocities.org/deskpins/) which can force the Remote Desktop Window to hover in front of other applications. Here is a screenshot of the Remote Desktop hovering in front of the Designer using Deskpins.  
![image](https://user-images.githubusercontent.com/47416964/90894800-71766800-e3c1-11ea-9a33-042fdb6fb259.png)
1. Start DAS by clicking **Save and Restart**
*After a few seconds its icon will become **blue**, showing that it has found the MC. If it fails check that the MC is running, the MC path is correct and that the Cluster Name is correct.*
## Configure Management Console for Desktop Automation.  
1. In MC/Admin/Devices you will see all available *DAS* under each Cluster.  
**his is proof that DAS can see MC, just like the blue icon in DAS, but it doesn't mean that MC can see DAS.*
1. In MC/Repository/Device Mappings add a Mapping that has your labels in both rows.  
*For most cases this is enough. In some rare cases you might map the labels to something else, if you changed mapping names, or import robots from elsewhere that use labels different to your labels*
## Configure your Robot to use a Desktop ##
1. Right-Click on the Robot Folder in **My Projects** and add a new **Automation Device Mapping**  
![image](https://user-images.githubusercontent.com/47416964/90895071-d762ef80-e3c1-11ea-9bb0-6fa1b808d45d.png)
1. Select **Management Console Based Device Mapping**  
1. Enter the **Cluster Name** and **Required Labels**. *Be careful of upper and lower case.*  
![image](https://user-images.githubusercontent.com/47416964/90895259-2b6dd400-e3c2-11ea-9bfa-ac6c79d356dc.png)
1. Add a **Call Desktop Automation Workflow** Step to your robot and add the device to the **Required Devices**.  
# Troubleshooting
If you have problems with the Robot connecting to DAS, do the following:  
1. Make sure that if you have connected to the Desktop using Remote Desktop that the window is NOT minimized.
1. Restart DAS by right-clicking its icon and selecting **Restart**.
1. Reload your robot, by clicking on the first step so that the **green triangle** becomes **blue**  and then press **Refresh**: this will reset all variables, and reload all device connections.  
![image](https://user-images.githubusercontent.com/47416964/90895715-db434180-e3c2-11ea-8b6a-84e585541fbe.png) 
![image](https://user-images.githubusercontent.com/47416964/90895794-f4e48900-e3c2-11ea-86ab-4a88848b87db.png)




