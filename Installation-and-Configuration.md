## Installation on a local machine or on a Web Server

The following steps are needed to setup the VoCol Environment either on a local machine or a web server.

1. First, we assumed that you are using a Linux-based operating system.
1. Next, to prepare the VoCol environment, you should have the following libraries installed: Java JDK, NodeJS, NPM, Git, and Turtle-validator packages with their respective versions or higher. They are listed in section **[Required libraries and tools](https://github.com/vocol/vocol/wiki/Required-libraries-and-tools)**. 
2. Make a new directory, in the following command-line "newFolder" is given but you are free to choose your own, then inside the new directory, clone VoCol repository as follows:
```
mkdir newFolder
cd newFolder
git clone https://github.com/vocol/vocol.git
```
3. Give the required execution permissions cmd on the new directory, again, the "newFolder" is assumed here.
```
chmod u+x  .
```
4. Enter inside "VoCol" folder and clear old saved data if any is exsit:
```
cd vocol
./helper/scripts/resetApp.sh
```
5. To install the dependent packages, first, let's start with [Turtle validator](https://github.com/IDLabResearch/TurtleValidator): this package is also needed to run the VoCol app. If you have the [NPM](https://www.npmjs.com/get-npm) package manager installed, then the following cmd should be given for installing this package:
```
sudo npm install -g turtle-validator
````
6. Then, install other packages listed in "package.json" 
```
sudo npm install
```
Semantic-Ui framework is used in VoCol development, a couple of selections need to be given while installing it. 
Select "Skip install" as follows: 
```
? It looks like you have a semantic.json file already.
  Yes, extend my current settings.
> Skip install
```
Then "Yes" for that Vocol is using "NPM Nice".
```
? We detected you are using NPM Nice! Is this your project folder? D:\vocolrepo\vocol
> Yes
  No, let me specify
```
Finally, give "public/semantic" as the location of Sematic-Ui in VoCol Project.
```
? Where should we put Semantic UI inside your project? (semantic/) public/semantic/
```
7. The last step is to start VoCol with:
```
npm start
```
8. Normally, you can access VoCol start page with http://localhost:3000 URL if the port number was not changed. If you clear old data as step 4 describes, then the configuration page will be displayed. Otherwise, you can use http://localhost:3000/config URL for configuring VoCol. Sometimes, the port number is also changed during our project's development, for that, you have a possibility to look-up the vocol access's port number and as well change it, by opening **bin/www** file if you are on the root path of VoCol.

9. To keep your repository synchronized with VoCol instance (for example when you push something), you should configure **a webhook path** on the hosting server which hosting you repository such (gitHub, gitLab, bitBucket ..) with the VoCol API: **http(s)://hostname(:port or /vocolInstancePath)/listener**. The important part to have this works, is to have an established connection between both hosting server and VoCol instance, either by having both of them publicly or locally accessible. As well, if you are not what is the meaning of webhook, then please read the following link, provided by gitHub, which explains its basics and how it can be configured [https://developer.github.com/webhooks/](https://developer.github.com/webhooks/) . Similarly, based on your repository hosting service, you can find a web reference about how can web hooks configured, indeed, with few searches and clicks with your favorite web engine.


## Installation using a Virtual Machine Image (Vagrant Box)

Installation of VoCol Environment using Vagrant technology is very straightforward and you will receive a number of benefits.

1. Vagrant allows running several VoCol boxes in single machine, which can be configured to monitor different repositories.

2. Using Vagrant Share mechanism, the content of the VoCol Envorinment can be accessed publicly.

3. You can customize the VoCol Environment by installing new tools to perform other Vocabulary Development related tasks, and share it with others as Vagrant Box.

4. Since it works as an isolated operating system, you can easily manage a Vagrant Box, by stopping, starting, replacing or moving to different machine it without affecting the other running systems.

5. It is easy to have always the latest version of VoCol, since we will provide regular updates of VoCol Box in Vagrant Cloud.

6. You have to install only VirtualBox and Vagrant, and all other necessary libraries and tools are within VoCol Box. 

7. This solution is compatible with all Operating Systems that are supported by Vagrant and VirtualBox.

The required time for complete installation and configuration of VoCol environment (after you install VirtualBox and Vagrant and download the VoCol Box) is less than 10 minutes.


### Installation using a Virtual Machine Image (Vagrant Box)

Prerequisite: Install VirtualBox and Vagrant, these are standard procedures and can be found on their respective Web Sites.

   1.1. Create a new folder.

   1.2. Open terminal to the location of the created folder.

   1.3. Run command: **vagrant init eis/vocol**
   
   1.3.1. Open the file Vagrantfile, which is created from the above command and uncomment the line that has the following content: 
	*config.vm.network "private_network", ip: "192.168.33.10"*
		 
   1.4. Run command: **vagrant up --provider virtualbox**
		 
   1.5. Run command: **vagrant ssh** (to enter in the vagrant box)

   1.6. Run command: **bash startup.sh** (installation is finished here, for making public accesible, follow steps 1.7 and 1.8)

   1.7. Open new terminal and navigate to the folder

   1.8. Create a public accessible URL, by running the command: **vagrant share --http 80 --name (desired name)**, 
	  e.g. **vagrant share --http 80 --name vocol** . 
        This will generate url: *vocol.vagrantshare.com*

   1.9. If you want to reset VoCol in initial state, run script resetVocol, i.e.: **sh helper/tools/resetApp.sh**
  
### Configuration of the VoCol Environment

2.1. Open Web Page: *http://192.168.33.10/config* (this is default IP address of the Guest machine when Vagrant is used for installing VoCol)

2.2. In the section **General info** provide the following information:
 
 2.2.1. Provide a Vocabulary Name to be shown in header of VoCol Web Application.

 2.2.2. Copy the URL generated from command in step 1.8. and put in the field **Hosting Server**.
      
     In our case was: http://vocol.vagrantshare.com (be sure to provide server url without */* in the end, a Web Hook that will be created to your repository will be is this format: http://<your server url>/listener , in our case http://vocol.vagrantshare.com/listener)

 2.2.3. Check **Web Hook** to put a web hook in client repository. 
       
     Note: After each push on the repository a payload event which contains information about the latest commit in JSON format will be generated by API of the repository service and sent to the URL of server specified in step 2.2.2. This will cause a pulling operation to get the latest changes from remote repository.
		
    // Imporant Note: this option should be unchecked only if the URL is the same from the previous configuration.
		
2.3. In section **Repository Info**, provide the following information:
        
     Important Note: Because of the complexity of integration of multiple tools and operations and asynchronous executing of processes, no message about wrong information will be appeared. You can verify whether the provided information is accurate by navigating to the Web Hook settings in the repository services. 
		
 2.3.1. Provide repository URL in the field **Repository**. 
		
     Note: Make sure to select HTTPS URL (not ssh) of repository. 
     Suppose the repository is: https://github.com/lavhal/testProj.git
		
 2.3.2. In **Branch Name**: enter the branch to be monitored by VoCol (after each push on this branch, VoCol will perform all actions, selected in section **Additional Services**). 
		
 2.3.3. In the fields **User** and **Password**, provide repository credentials.
        
     Important Note: Since these information will be used create a Web Hook in the repository service, the user has be the owner of the repository. In addition, the TurtleEditor and Client Side Hooks will be attached to the repository if they are selected in the "Additional Services" section.
		
     Note: Credentials will be removed immediately after the configuration process is finished.
     Note: If you do not prefer to write the repository credentials, then:
     1. Uncheck the following options: "Web Hook", "Turtle Editor", "Client Side Hooks" and put arbitrary data on the respective textboxes.
     2. Create a Web Hook to your repository in this format: http://<your server url>/listener
     

2.4. In the **Additional Services** section, select the services the you want to be performed by VoCol and to be shown in VoCol Web Application.
		 
2.5. In the section **Serialization Formats**, select the formats that you wish to be provided by VoCol through **Content Negotiation** mechanism.

2.7. Provide a description for the Vocabulary Project that will be shown on the HomePage.
	
2.3. Click **Save Configuration**
		  
     Wait few moments until new configuration will be applied. You may verify this by checking if the web hook is created and a *VoColClient* is attached to the repository (if you already checked the respective services).

Process of installing and configuration of VoCol is finished here.

This process needs to be done only once and as well configuration changes are required.

The following screen cast shows in details all steps listed above.

<a href="https://drive.google.com/file/d/0By1pR7FDcH8obUV6OEpxeDZ3MFk/view?usp=sharing" target="_blank"><img src="https://github.com/vocol/vocol/blob/documentation/VoColInstallingAndConfiguring.png" 
alt="VoCol Installation and Configuration"  width="440" height="280" border="10" /></a>

This solution is tested in OS Ubuntu 14.04 LTS.