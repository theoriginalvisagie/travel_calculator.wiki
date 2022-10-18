# Developer Docs:

Here we will run through all the important parts to get you up and running with building your first app with the framework.

**NB! Please note that this version of the framework is still in the Beta phase and important updates will be released.**

## Important Information:

### System Information:
 - PHP Version built upon: _php8_
 - Database: MySQL
 - Framework Version: _v1.0.0_

### Libraries Used:
 - jQuery _v3.6.0_
 - FontAwesome _v6.1.1_
 - Bootstrap _v5.2_
 - SweetAlert2 _v11_
 
### Custom Built Libraries:
 - MySQL _v1.0_
 - InterfaceComponents _v1.0_
 - GlobalOperations _v1.0_
 - ImmortalCSS _v1.0_ 

## Your First App:

To get started with building an app using the system, head over to the [repo](https://github.com/theoriginalvisagie/travel_calculator) and hit clone.

Once you have cloned it there are a couple of steps we need to complete before we can start building.

### Step 1: The folder structure:

The folder structure is as follows:

![Screenshot_25](https://user-images.githubusercontent.com/67701001/196273078-8789b4fc-dfad-4705-a434-be7b378d53cf.png)

 - admin
  > - Ajax: _global ajax functions being used_
  > - AppImages: _Default images being used i.e. logos_
  > - Includes: _Headers/Footers_
  > - Libraries
  > - Modules: _The main bread_
  > - script: _Global JavaScript_
  > - style: _Global Style_
  > - SYSTEMREC: _All additional images/docs are stored here_
  > - .htacess
  > - controller.php: _The main brain of the system_
  > - includes.php: _All global includes_
 - .htaccess
 - config.php: _DB Information, Default url's_
 - forgot_password.php
 - index.php
 - login.php
 - register.php

### Step 2: Set Up A Database
For this tutorial we are going to set up a MySQL database.

Head over to phpMyAdmin and create a new database, you can call it whatever you like.

![Screenshot_26](https://user-images.githubusercontent.com/67701001/196420343-b8daed66-5bac-4061-8a51-2d0a59d06b77.png)

The it is as simple as importing the SQL file that comes with this repo.

### Step 3: Your First Module.

The main brains of the system is controller.php. In order for the system to be able to display your module you will have to your database and insert a new record into the "modules" table.

![Screenshot_27](https://user-images.githubusercontent.com/67701001/196420905-ce737fcf-0524-423e-a386-503ec598272c.png)

You can add the following information into the respective fields:
 - Name _The name of the menu item that will appear_
 - Object _The objects parent class name_
 - Icon _The FontAwesome icon that you would like to appear in the menu_
 - Is Active _If this is set to "1" your module will be displayed in the menu and it will be accesable_

**NB!** Take note of the text you entered as the Object name in your table.

Next open up the project in your favorite IDE/text editor. We will need to go and create one folder and two files.

Navigate to the folder that is named "Modules" and go and create a new folder within it that has the same name as the object you entered into the database.

![Screenshot_28](https://user-images.githubusercontent.com/67701001/196421870-7821b990-581e-4738-92e8-0018ca57657f.png)

![Screenshot_29](https://user-images.githubusercontent.com/67701001/196422002-e248fb81-d3ee-4b27-8cde-d8d629c91d08.png)

As you can see, the folder name is the same as object name in the table i.e. "BiClass".

After that within the folder BiClass we created two more files, one called "index.php" and another called "BiClass.php".

**NB!** It is important that your Module Folder and your Main class be named the same as the "object" field in your table.

