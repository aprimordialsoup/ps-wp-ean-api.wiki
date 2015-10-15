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


#### Error Reporting

By default MAMP is set to hide all PHP errors, which makes debugging a nightmare. You will need to turn on error reporting by manually editing a PHP setting in a php.ini file. Find your MAMP installation in your file explorer, and drill down into the /bin/ folder, then into the /php/ folder, then into the /php5.6.10/ folder (if you configured your MAMP as in the images above), then into the /conf/ folder, where you will find "php.ini". Open this file, and scroll down to line 277. You will find a directive that looks like this: "display_errors = Off". Change it to say "display_errors = On", and save your changes. This makes sure that PHP errors are output to the screen.


#### Starting MAMP

When you first launch MAMP, you will see the following display in the top-right-hand corner of the application:  
[[images/mamp_stopped.png]]  
In order to start the Apache (web server) and MySQL (database server), you need to click the "Start Servers" button:  
[[images/mamp_start_servers.png]]  
It takes a few moments, but after a while, you should see this:  
[[images/mamp_started.png]]  
And if you need to make any changes to the configuration, or restart the server, you will need to click the "Stop Servers" button:  
[[images/mamp_stop_servers.png]]  

#### Accessing your Local Server

If everything worked correctly, you should be able to click the "Open WebStart page" button on the MAMP window, and direct your browser to open a local page. This page is served up by MAMP, and you should see something that indicates things are working:  
[[images/mamp_welcome.png]]  

While you're here, you will want to access your "phpMyAdmin" and create a database for your WordPress installation. If you scroll down, you will see the information about your database presented like this:  
[[images/mamp_mysql.png]]  
Click the "phpMyAdmin" link to administer your database.

#### Create a New Database

At the top of phpMyAdmin, is your navigation bar, where you will find different links. Select "Databases" to administer the different databases inside MySQL:  
[[images/phpmyadmin_select_databases.png]]  

Now enter "**wordpress**" to create a new database by the name of "wordpress" where your WordPress installation will store it's data:  
[[images/phpmyadmin_create_new_database.png]]  


Now you have your MAMP set up, which is running your Apache Server, your MySQL Server, and you have your wordpress database created. You are now ready to install WordPress itself.


## Step 2 - Download WordPress

Navigate here: https://en-ca.wordpress.org/download/ to download the PHP files for WordPress.

Download the ZIP file of the Latest Release.  

Unzip the contents of **wordpress-###-en_CA.zip** into the **Document Root** folder of your MAMP installation.
(By default, the Document Root is located inside the /MAMP/ folder, inside the /htdocs/ sub-folder, however, you can change the location on the "Web Server" tab shown above.)

## Step 3 - Configure WordPress

Once done, navigate to your [http://localhost/](http://localhost/) to access your local installation of WordPress. When accessing it for the first time, you will be presented with a screen like this:  
[[images/wordpress_welcome.png]]  
Click the "Let's Go!" button to proceed to the configuration.

On this page, you will need to fill out your database information, which you saw earlier on the MAMP WebStart page. If you configured everything with default settings, your database settings should be similar to this:  
[[images/wordpress_configure.png]]

Make sure you put "**eanapi_**" as the "**Table Prefix**".

Click the "Submit" button to proceed and check if WordPress can communicate with your database. If everything is okay, you will see one last screen with a "**Run the install**" button. Click this button, and WordPress will initialize your database and create all the necessary tables.

#### Configure your Web Site

The next step will ask you to configure your website. Since we are just installing this for testing, it doesn't matter what information you put here.  
For "Site Title" I used "EAN API".  
For "Username" I used "admin".  
For "Password" I used "admin".  
(**Please note**, this is extremely insecure and a very bad practice to do so. If you are ever installing WordPress for other purposes or on a production environment, make sure you use a different username, and a secure password.)  

Finally click the "Install WordPress" button to finish creating the configuration file.  

You should now see the "Success" screen, and be able to access your WordPress site, as well as the Admin panel using the username and password you created. Test this by navigating to [http://localhost/](http://localhost/) and you should see your web site's home page with a "Hello World" post. Then go to [http://localhost/wp-admin/](http://localhost/wp-admin/) and you should see a WordPress login screen, where you can log in using the username/password combo you created above.  
[[images/wordpress_login.png]]  

The Front-End of the site is what the end-user will be looking at:  
[[images/wordpress_front_end.png]]  

Where as the Admin side is what the user of our plugin will be using to administer and configure the settings:  
[[images/wordpress_admin_side.png]]  


