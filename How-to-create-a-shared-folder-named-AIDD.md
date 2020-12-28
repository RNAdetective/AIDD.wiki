### How to create a shared folder to store results

A.	create a shared folder on your host system.  

* Create your folder on your host system and make sure you give it share permissions to edit files.
* Name your folder AIDD.
* Go into the setting in the virtualbox and click on shared folders. 
* Click on the folder icon with the + sign on top of it.  

<p align="center">
<img src="https://raw.githubusercontent.com/RNAdetective/AIDD/master/steps/step7.png">
 </p>
 
<p align="center">Step 1 shared folder setup<p align="center">

* This will create a popup window and you should select you folder path by clicking the drop down option and click on other.  
* This will create a pop up window and you can select your new shared folder AIDD. 

<p align="center">
<img src="https://raw.githubusercontent.com/RNAdetective/AIDD/master/steps/step8.png">
 </p>
 
<p align="center">Step 2 shared folder setup<p align="center">
	
* Make sure you share your folder in windows right click, then select properties from the drop down menu then click the sharing tab and click the share button

<p align="center">
<img src="https://raw.githubusercontent.com/RNAdetective/AIDD/master/steps/step9.png">
 </p>
 
<p align="center">Step 3 shared folder setup<p align="center">
	
<p align="center">
<img src="https://raw.githubusercontent.com/RNAdetective/AIDD/master/steps/step10.png">
 </p>
 
<p align="center">Step 4 shared folder setup<p align="center">

* After you select the folder the pop up will close and you should make sure the auto-mount box is checked and the read-only box is not checked 

<p align="center">
<img src="https://raw.githubusercontent.com/RNAdetective/AIDD/master/steps/step11.png">
 </p>
 
<p align="center">Step 5 shared folder setup<p align="center">

* Then click ok.
* Your new folder should show up on the list then click ok.  
* Now start the virtual box and you should see you new folder AIDD under devices in the folder menu.  
* Then use this path for the pipeline it should be /media/sf_AIDD.


<p align="center">
<img src="https://raw.githubusercontent.com/RNAdetective/AIDD/master/steps/step12.png">
 </p>
 
 
<p align="center">Step 6 shared folder setup<p align="center">

___

### These are other options to create hard drive space for AIDD explained below however to run default AIDD it is recommended to use the shared folder option as already outlined. If you choose the other options AIDD cannot be run from the icon on the desktop.

___

B.	If you choose the external drive make sure you set up the virtual box to recognize your drive.  

* Do this by going to the settings and selecting USB.  
* Make sure you have the right 2.0 or 3.0 option selected and click add device.  
* Then select the appropriate device from the menu.  
* Then apply changes and restart the virtualbox.  
* The final path should be /media/user/whatever you named you external drive and this needs to be entered in the command prompt instead of /media/AIDD
* Alternatively you can add a folder to the external drive and then share this folder as described in A

C.	If you choose the internal drive use these instructions to add an internal hard drive space. 

* Click settings and then select Storage.  
* Highlight Controller: SATA and then at the bottom there is a blue drive button with a green plus select this one.  
* Two options will appear select the add hard disk option.  
* Click create new disk and in the new window select VHD (virtual hard disk) then click Next.  
* Select Dynamically allocated up to appropriate size for your project and machine we suggest no smaller then 500GB. 
* The new drive should appear in the list.  
* Now you can open the virtual machine and you will have to format the new disk before you can use it.  
* Go to search computer and type in disks. 
* Click on the disks icon that appears. 
* A new window will pop up and on the left will be a list of disks.  
* Select your new hard drive and then click on the circle icon in the upper right corner which is the settings menu.  
* Select format from this menu.  
* In the new window select quick overwrite and click format. 
* Once this is done select the + icon near the middle of the window.  
* In the new pop up window don’t change any options just add a name in the name box.  
* Once this is done close click the triangle “play” button to mount the drive and close the windows.  
* Your new drive should appear below computer in the folder menu.  
* Supply this path to the first prompt in the pipeline.  
* The final path should be /media/user/”whatever you named it”

___
