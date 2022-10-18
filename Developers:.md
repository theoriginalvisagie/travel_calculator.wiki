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

### Step 3: Configuring Settings:
We will need to change a couple of things in a couple of files in order for the system to know what routing to use and to which database it needs to connect.

The files we are going to edit are as follows:
1. config.php
2. Top level .htAccess
3. Admin level .htAccess

Open up the config.php file and you will see right at the top are your database details.

![Screenshot_30](https://user-images.githubusercontent.com/67701001/196423090-ada8b82f-2ded-4eba-bf8e-95c3ed66d767.png)

They are as follows:
 - DB_HOST: Server where your database is located, in our case, because we are running locally it is just "localhost"
 - DB_USER: The username associated with your database
 - DB_PASS: The password for your database
 - DB_NAME: The name of your database.

Change the details and the system will through an error if something is wrong.

Last thing to change within in config.php is the ```URLROOT``` variable.

![Screenshot_32](https://user-images.githubusercontent.com/67701001/196425633-d3baf19e-4738-4265-acee-4b986b12dda7.png)

When running locally all you do is replace the part after localhost with you project name and it should look like this.
```
define("URLROOT", "http://localhost/Travel_Calculator");
```

Next, your two .htAccess files.

Open up both of them and change the following:

![Screenshot_31](https://user-images.githubusercontent.com/67701001/196423954-1362cd1c-fc66-471c-927c-bb170ac3ceda.png)

Change the part that says ```/project_name/``` to your project name, in our case it will be ```/Travel_Calculator/```.

Change the part that says ```".:C:/path/to/project"``` to your path to your project. In our case it will be ```.:C:/xampp/htdocs/Travel_Calculator/```.

Copy both these lines and past them into the second file.

The first file should look as such:
```
RewriteEngine On
RewriteBase /Travel_Calculator/
Options +FollowSymLinks
php_value include_path ".:C:/xampp/htdocs/Travel_Calculator/"
```

And the second file should look as such:
```
RewriteEngine On
RewriteBase /Travel_Calculator/
Options +FollowSymLinks
php_value include_path ".:C:/xampp/htdocs/Travel_Calculator/"

RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d

RewriteRule !.(js|gif|jpg|png|css|eot|svg|ttf|woff|woff2|map|graph)$ admin/controller.php
```

### Step 4: Your First Module.

The main brains of the system is controller.php. In order for the system to be able to display your module you will have to go to your database and insert a new record into the "modules" table.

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

Once you have done this, you can navigate to your URL of where the project is stored within a browser and you can create a new account and you should see your module pop up on the left hand menu.

![Screenshot_33](https://user-images.githubusercontent.com/67701001/196426280-7e6f423e-2b9e-4bb9-a0c3-4d6030361b4d.png)

Let's create a simple table that will have CRUD capabilities.

Navigate to your Newley created folder and open up the main class file. In here create your standard class structure and constructor:

```
<?php
    class BiClass{
        function __construct(){
            
        }        
    }
?>
```

After that create a function called "myFirstTable" and copy the code below into it.

The full function should look as such:

```
function myFirstTable(){
 $sql = "SELECT * FROM transport_types";
 $table = "transport_types"
 $name = "transport_types_table";
 $dontShow = "id";
 $actions = "";
 createTable($sql, $table, $name, $dontShow, $actions, $view=true);
}
```

The variables are as follows:
 - $sql: The SQL statement you will be running
 - $table: The table in your database that you will be selecting data from
 - $name: The name of your HTML table element
 - $dontShow: The columns of your selected database table that you wish not to display.
 - $actions: Custom actions that you want to use instead of the systems default View/Edit/Remove ones.

Navigate to your index.php page and include the following to lines at the top:

```
require_once("includes.php");
require_once("BiClass.php");
```

The first require is the global includes, this gives you access to the systems built-in libraries.

The second one is your parent class that you have created.

After that you will have to instantiate your class as an object and the clas the "myFirstTable" method.

```
$bi = new BiClass();
$bi->myFirstTable();
```

After this you can refresh your page and you will see a table appearing with full Create Read Write and Update functionality.


![Screenshot_34](https://user-images.githubusercontent.com/67701001/196438839-8f58cf55-9d5e-45eb-b93a-b5a3699db0f4.png)

index.php full code:
```
<?php
    require_once("includes.php");
    require_once("BiClass.php");
    $bi = new BiClass();

    $bi->myFirstTable();
?>
```

BiClass.php full code:
```
<?php
    class BiClass{
        function __construct(){
            
        }

        function myFirstTable(){
            $sql = "SELECT * FROM transport_types";
            $table = "transport_types";
            $name = "transport_types_table";
            $dontShow = "id";
            $actions = "";
            createTable($sql, $table, $name, $dontShow, $actions, $view=true);
        }
        
    }
?>
```

There you have created your very first CRUD.

## Additional Information:

The system encompasses quite a couple of functionalities.

All the relevant functions/methods that are pre built into the system are located in the Libraries Folder under Admin.

![Screenshot_35](https://user-images.githubusercontent.com/67701001/196441679-21861bc0-e9e3-4d10-af6a-fe6b83933988.png)

The folders/files are used for the following:
 - GlobalOperations: _Pre Built methods i.e. Calculating business days/ creating GUIDS etc._
 - ImmortalCSS: _Basic custom built theme for the system_
 - InterfaceComponents: _A couple of HTML elements that get's built with a simple function call. i.e. DropDowns, checkboxes, HTML tables etc._
 - MySQL: _A lightweight MySQL class that manages executing sql commands_

All the functions have been documented within these files so you will know exactly how to call and use them.


