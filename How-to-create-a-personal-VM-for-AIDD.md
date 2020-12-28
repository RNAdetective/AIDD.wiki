___

### Creating personal VM to run AIDD or you can follow the same instructions to create an ubuntu instance to run on server such as amazon just start with step 5 and enter that command into your previously set up instance version of ubuntu 18 instance
(advanced users who want to make adjustment to default settings)
If you prefer to create your own virtualbox instead of downloading the premade image follow this next series of steps.  But you do not have to do these if you are going to use the premade virutalbox.

1. use the following link to download ubuntu 18.04 (other version of ubuntu might not install the tools correctly).
```
http://releases.ubuntu.com/18.04/
```
if you wish to create a new VM click the desktop image
if you wish to create a instance then click the instance image
and wait for it to finish downloading before moving on to the next steps

2. Go to create new machine in the oracle virtual machine window by clicking the new button

* select a name, put in linux and ubuntu 64 

<p align="center">
<img src="https://raw.githubusercontent.com/RNAdetective/AIDD/master/steps/setupAIDDstep1.png">
 </p>
 
<p align="center">Step 1 AIDD setup<p align="center">

* select how much RAM to designate to AIDD

<p align="center">
<img src="https://raw.githubusercontent.com/RNAdetective/AIDD/master/steps/setupAIDDstep2.png">
 </p>
 
<p align="center">Step 2 AIDD setup<p align="center">

* then click VDH create virtual hard disk now and select at least 40G of storage space to create the hard disk.

<p align="center">
<img src="https://raw.githubusercontent.com/RNAdetective/AIDD/master/steps/setupAIDDstep3.png">
 </p>
 
<p align="center">Step 3 AIDD setup<p align="center">
	
<p align="center">
<img src="https://raw.githubusercontent.com/RNAdetective/AIDD/master/steps/setupAIDDstep4.png">
 </p>
 
<p align="center">Step 4 AIDD setup<p align="center">

<p align="center">
<img src="https://raw.githubusercontent.com/RNAdetective/AIDD/master/steps/setupAIDDstep5.png">
 </p>
 
<p align="center">Step 5 AIDD setup<p align="center">

* Click create

<p align="center">
<img src="https://raw.githubusercontent.com/RNAdetective/AIDD/master/steps/setupAIDDstep6.png">
 </p>
 
<p align="center">Step 6 AIDD setup<p align="center">
	
* Your new VM will now appear on your list of images. Make sure you have the apporpriate settings for RAM and CPU by highlighting you VM and clicking on the settings button.

<p align="center">
<img src="https://raw.githubusercontent.com/RNAdetective/AIDD/master/steps/setupAIDDstep7.png">
 </p>
 
<p align="center">Step 7 AIDD setup<p align="center">

<p align="center">
<img src="https://raw.githubusercontent.com/RNAdetective/AIDD/master/steps/setupAIDDstep8.png">
 </p>
 
<p align="center">Step 8 AIDD setup<p align="center">

3. Now double click the new VM image and when it asks where to load from click on ubuntu 18.04 file in your file system.
 
 * This will tell VM were to get install files from.
 
<p align="center">
<img src="https://raw.githubusercontent.com/RNAdetective/AIDD/master/steps/setupAIDDstep9.png">
 </p>
 
<p align="center">Step 9 AIDD setup<p align="center">

<p align="center">
<img src="https://raw.githubusercontent.com/RNAdetective/AIDD/master/steps/setupAIDDstep10.png">
 </p>
 
<p align="center">Step 10 AIDD setup<p align="center">
 
<p align="center">
<img src="https://raw.githubusercontent.com/RNAdetective/AIDD/master/steps/setupAIDDstep11.png">
 </p>
 
<p align="center">Step 11 AIDD setup<p align="center">

* Please note to run STAR aligner option you must select at least 40G of RAM.  
* Check the settings system.  
* Then check motherboard and processor make sure all the blue markers are in the green for your machine if not then you need to find a computer with the required specs to run AIDD fully.  

 4. Install ubuntu following prompts until it is done.
   first click install
   then use default english highlighted
   then select minimal installation and make sure third-party software is turned off then click continue
   select the option erase disk and install ubuntu then click install now
   click continue when the warning message pops up
   then click continue
   userMake sure you use username = user and password = password you can also select to log in automatically.
   
 * Now ubuntu is installing when it is finished it will ask you to reset even if you follow the prompt for a system reset you still need to manually close you VM by clicking on the X and make sure you poweroff not save the state and re-start.   

5. Now restart your newly creaeted VM

6.  Once you load your new virtual box open command prompt.  When your VM starts it will have a pop up just click next until you can click done then this will close that window. If it asks you to do updates click on no. 

7. Next you need to get and run AIDD Instance setup scripts from github.  Download scripts by copy and paste the following command into the terminal.

```
sudo apt-get install git
#answer y
```
When git is done installing copy and paste the following

```
git clone https://github.com/RNAdetective/AIDD.git
chmod +x ~/AIDD/Instancesetup/set_up.sh
cp ~/AIDD/Desktop/setup_AIDD.desktop ~/Desktop
chmod +x ~/Desktop/setup_AIDD.desktop
```
Now you are ready to install AIDD by double clicking the icon on the desktop Setup_AIDD.
Follow the onscreen prompts to finish the setup

<p align="center">
<img src="https://raw.githubusercontent.com/RNAdetective/AIDD/master/steps/setupAIDDstep12.png">
 </p>
 
<p align="center">Step 12 AIDD setup<p align="center">

8. The program will run and ask you for the following prompts

* Follow instructions while setup runs 
    first it will ask if you want to setup AIDD type yes
    then it will ask for your user name type the user name you picked when setting up ubuntu for default location type /home/user
    next it will ask you to supply your password that you created when you setup ubuntu default here is password
    oracle will then prompt you after a few seconds to hit enter to install updates for java and to install both java versions needed for the pipeline
    It will then pause again for the older version of java hit enter again
    Next it will ask if you want to install the softward package type y
    then a pop up window will ask you to hit ok then make sure you pick yes and hit enter
    When operating system and basic tools are done updating then AIDDtools are downloaded and installed from static copies
    then next pop up will ask you to hit enter
    it finish after it downloads the AIDD scripts from github.

Close the virtualbox and restart again Then from the devices tab select insert guest additions CD image. When it asks if you would like to run the CD image click yes then enter the password for user then click authenticate.  Let the command run then when prompt hit return to close the window.

<p align="center">
<img src="https://raw.githubusercontent.com/RNAdetective/AIDD/master/steps/setupAIDDstep13.png">
 </p>
 
<p align="center">Step 13 AIDD setup<p align="center">

Then paste the following command into the terminal to add shared folders to your virtual image

```
sudo usermod -a -G vboxsf user
```

Then shutdown the VM and make sure you go back and create a shared folder if you did not make your virtual harddrive big enough to store all your data also make sure you adjust the processor and RAM according to the directions above to the right settings for AIDD and then restart the VM to run AIDD.

___
