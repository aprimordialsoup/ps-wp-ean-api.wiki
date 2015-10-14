This guide talks about how to install WordPress on your local computer for development and testing.

## Step 1 - Set up a Local Web Server

#### Download MAMP

Navigate here: https://www.mamp.info/en/downloads/ to download and install MAMP.  

Make sure you are downloading the application for your operating system (Windows or Mac), and the correct version.  

#### Install MAMP

The installer will install both the regular free version, and the paid PRO version. We will obviously be using the **regular free version**.

When running the application, make sure you run "MAMP" and NOT "MAMP PRO".

When first launching MAMP, you should see the following screen:
[[images/launching_mamp.png]]  
Uncheck the checkbox so that it doesn't bug you again to launch the paid version, and click "Launch MAMP".

#### Configuring MAMP

MAMP by default installs with different options on Windows vs Mac. You should be able to keep whatever settings you like, but if you want to share links or configuration files between team members, you may want to configure your settings the same as everyone else.

This is the screen you will get when you launch MAMP:  
[[images/mamp.png]]  
Click the "Preferences..." button in order to access the settings. You will see four tabs at the top: "Start/Stop", "Ports", "PHP", and "Web Server". Go through them and configure the settings to your preferences. If you don't have a preference, then configure them to match the rest of the team:

"Start/Stop":  
[[images/mamp_start_stop.png]]  

"Ports":  
[[images/mamp_ports.png]]  
(these are the default settings for Mac; however, if you click the "Set Web & MySQL ports to 80 & 3306", then you will be set up with the default settings that everyone should use;)  
[[images/mamp_ports_defaults.png]]  

"PHP":
[[images/mamp_php.png]]  

"Web Server":  
[[images/mamp_server.png]]  

#### Starting MAMP

When you first launch MAMP, you will see the following display in the top-right-hand corner of the application:  
[[images/mamp_stopped.png]]  
In order to start the Apache (web server) and MySQL (database server), you need to click the "Start Servers" button: [[images/mamp_start_servers.png]]  
It takes a few moments, but after a while, you should see this:  
[[images/mamp_started.png]]  
And if you need to make any changes to the configuration, or restart the server, you will need to click the "Stop Servers" button: [[images/mamp_stop_servers.png]]  

#### Accessing your Local Server

If everything worked correctly, you should be able to click the "Open WebStart page" button on the MAMP window, and direct your browser to open a local page. This page is served up by MAMP, and you should see something that indicates things are working:  
[[images/mamp_welcome.png]]  


## Step 2 - Download WordPress

Navigate here: https://en-ca.wordpress.org/download/ to download the PHP files for WordPress.

Download the ZIP file of the Latest Release.  

Unzip the contents of **wordpress-###-en_CA.zip** into the **Document Root** folder of your MAMP installation.
(By default, the Document Root is located inside the /MAMP/ folder, inside the /htdocs/ sub-folder, however, you can change the location on the "Web Server" tab shown above.)

## Step 3 - Configure WordPress


