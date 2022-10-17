# User Docs:

Follow along with these instructions to get started with using the system.

1. [Logging in / Creating an account](https://github.com/theoriginalvisagie/travel_calculator/wiki/Users:#logging-in--creating-an-account)
2. [The Home Page](https://github.com/theoriginalvisagie/travel_calculator/wiki/Users:#the-home-page)
3. [Setting up the system](https://github.com/theoriginalvisagie/travel_calculator/wiki/Users:#setting-up-the-system)
4. [Adding Employees](https://github.com/theoriginalvisagie/travel_calculator/wiki/Users:#adding-employees)
5. [Getting Travel Allowance Data](https://github.com/theoriginalvisagie/travel_calculator/wiki/Users:#getting-travel-allowance-data)

## Logging in / Creating an account

When you first land on the Login Screen you have three options.

![Screenshot_1](https://user-images.githubusercontent.com/67701001/196243414-d7da9e05-c005-4565-b8da-ba25f8830799.png)

 1. Login in using an existing account
 2. Change your password if you forgot it
 3. Register a new account.

### Login Using an existing account:
Simply enter your username and password and click on the "Login" button. If the entered details are correct, you will see a welcome message as below and the you will be redirected to the home page after a couple of seconds.

![Screenshot_2](https://user-images.githubusercontent.com/67701001/196243601-fac0d6e0-f785-448e-a5f9-a21094bd3a4d.png)

### Changing a forgotten password:
Click on the link next to the Forgot you password(3).

You will be redirected to the following page: 

![Screenshot_3](https://user-images.githubusercontent.com/67701001/196243952-8c01adbf-509c-44f5-9c1e-bc12765bf29a.png)

Enter your username and email address and click on Check Details.

If the system finds your details you will be asked enter a new password and the reconfirm it.

![Screenshot_4](https://user-images.githubusercontent.com/67701001/196244849-1755b284-dd57-4fa4-950a-4cedff0ac033.png)

After you have entered all the correct information click on Reset and you will have reset your password and can proceed to login to your account.

### Registering a new account
Click on the option that says Sign Up.

![Screenshot_5](https://user-images.githubusercontent.com/67701001/196245080-f6efb997-babc-4305-9563-ce13b6649f37.png)

![Screenshot_6](https://user-images.githubusercontent.com/67701001/196245541-4effc36e-68bf-4f9d-95da-7c298aef9107.png)

Fill in the following details:
1.  A username (will appear in green if it is available).
2. Your email address (will appear in green if not previously used).
3. Password (Follow the instructions that pop up as you start typing).
4. Confirm your chosen password.

When you have finished entering the relevant information click on the button that says "Sign Up". If everything is correct you will receive a message sating that you have created an account and will be redirected back to the login page to log into your account.

## The Home Page

The Home page is where you will land when you have logged into your account.

![Screenshot_7](https://user-images.githubusercontent.com/67701001/196246780-d5f90015-fdac-4853-83fa-41278f339b61.png)

1. The main way to navigate between different modules of the system.
2. If a module has a submenu you will be able to access it by clicking on the up down arrows.
3. Main tabs for current module.
4. Sub tabs for current module.
5. Date filter for displayed data.
6. Dropdown for extra options related to your account.
7. Manual add for data.

## Setting up the system

In order to start using the system to calculate your employees total travel allowance, we will need to set up the system first.

Navigate on the left side menu and click on the up down arrows. You will see the following options
 - Departments
 - Transport Type

![Screenshot_8](https://user-images.githubusercontent.com/67701001/196247615-459fc55d-8cd3-479a-9dc7-75072ee79d44.png)

### Departments
This is where you will add all the the different departments of your organization that your employees belong to.

Click on Departments and you will be redirected to set them up.

![Screenshot_10](https://user-images.githubusercontent.com/67701001/196248953-c6d26f7b-0b62-4c20-aaa0-0b395e9fb49f.png)

1. Edit the current record
2. Remove the current record
3. Add a new record

When you want to add a new record, click on the green "Add Entry" button and a pop up will appear and fill in the information and click on save.

![Screenshot_9](https://user-images.githubusercontent.com/67701001/196249196-ee85d702-8748-4944-a95c-357ff1ee3281.png)

### Transport Types
In this section you will set up all the different transport types that your employees use.

**NB!** The system uses an API to get the latest data available for the different transport options.

Click on the submenu item under Employees called Transport types.

![Screenshot_11](https://user-images.githubusercontent.com/67701001/196254220-fc438f17-a726-471d-80b4-063d34b6c6c7.png)

You will see the following screen pop up:

![Screenshot_12](https://user-images.githubusercontent.com/67701001/196254996-36a05557-0328-4346-8e7c-e8e015672386.png)

1. The orange sync button syncs the data in the database with the data from the API. the date next to it is when last the data was updated.
2. Add a new transport type
3. Edit/Remove a record from the database.

When you click on the sync button a message will appear indicating that the data has successfully synced:  

![Screenshot_13](https://user-images.githubusercontent.com/67701001/196256795-7ad1f3ab-89bc-4ef4-a4f5-e9b5e491708d.png)

After everything is set up and done syncing, we can move on to the next step by adding employees.

## Adding Employees

Click on the word "Employees" on the left hand menu. This will redirect you to the page where you can add all the employees in your current organization.

![Screenshot_14](https://user-images.githubusercontent.com/67701001/196258210-aaf17844-ace3-4cb3-a317-5c8f5564994c.png)

You will land on the following page:

![Screenshot_15](https://user-images.githubusercontent.com/67701001/196258469-160decc3-e663-400e-bd56-db6f2eb36a5d.png)

1. Add a new employee
2. Edit/Remove current record
3. View additional settings/data of selected employee

When adding a new employee, click on the green "Add Entry" button in the top left of the screen.

You will see the following pop up:

![Screenshot_16](https://user-images.githubusercontent.com/67701001/196258861-0d5dc5fa-89ad-43ca-ae52-efb05ba6b62b.png)

The following information can be entered into their respective fields: 
 - First Name
 - Middle Name
 - Last Name
 - Email
 - Contact Number
 - Department: The department this employee belongs to in your organization
 - Workdays Per Week: The amount of days the employee comes into the office
 - Workdays: The days the employee comes into the office i.e. Monday, Tuesday etc.
 - Default Transport Method: The transport method this employee uses to commute to and from the office
 - Default Distance: The distance the employee travels to the office **NB** this is one way i.e. to the office **OR** from the office
 - Travel Allowance: Yes/No Does the employee get a travel allowance
 - Start Allowance From: The start date from when the employee was given a travel allowance.

Once you are done filling in all the relevant information, scroll down and click on the green "Save" button.

Once you are done adding your employees, you can now either continue using the system, or go and view additional information/settings of each employee.

To view additional information/settings, click on the blue "View" button at the end of the row of the employee.

![Screenshot_17](https://user-images.githubusercontent.com/67701001/196260414-d4051ac8-9571-4058-8955-c39097cb4595.png)

This will take you to the following screen:

![Screenshot_18](https://user-images.githubusercontent.com/67701001/196261329-4318ff88-8894-48a5-b118-b97f039754f4.png)

1. The current Employee you are viewing 
2. The subcategories of information pertaining to the current employee **NB** when changing information the system automatically save the new data.
3. a - Choose a photo for the employee
3. b - upload the chosen photo to the system

Once all of this data is entered we can now go and see how much we need to pay each employee their travel allowance.

## Getting Travel Allowance Data

On the left hand menu click on the option that says "Home".

![Screenshot_19](https://user-images.githubusercontent.com/67701001/196263438-b3c1c4b4-85b6-4361-bd8b-a55f1dac7924.png)

The following screen will appear:

![Screenshot_20](https://user-images.githubusercontent.com/67701001/196263935-b37ca581-ec58-40d2-a5c9-168969feec5e.png)
1. The main tabs
2. Sub Tabs
3. Date filter
4. Current Status of each record
5. Actions to take for each record
6. Manual entry of a record

### Main Tabs:
These tabs differentiate between the daily approval which is where every day a new set of data will appear for that current day, stating what each employee should earn for that days travel and the current status of the record.

### Sub Tabs:
This is where you can choose to view all pending OR all Approved OR all Denied allowances.

### Date filter:
By default the date filter is set to the current day, however if there are other records you wish to see, change the first or last date to different days and click on the "Filter" button.

### Current Status of each record:
The records are grouped into three categories:
 - Pending
 - Approved
 - Denied

Only the approved records will be used to calculate the total allowance for each employee.

### Actions to take for each record:
You can either approve or deny a record for each employee, you will see that there are two records per employee. One for commuting to work and one from commuting from work.

### Manual entry of a record:
If need be you can add a manual entry for a specific date for an employee.


## Overview

This is where you will see all the data to keep your employees happy and to make sure you pay them the correct amount for their travel allowance.

Navigate and click on the "Overview" tab next to Daily allowance.

![Screenshot_21](https://user-images.githubusercontent.com/67701001/196268151-bbe8d295-94a5-4fe9-a920-91475889e2f7.png)

You will be presented with the following screen:

![Screenshot_22](https://user-images.githubusercontent.com/67701001/196268407-a4d1af28-96b3-4aba-9ee2-69caf51c51d0.png)

1. Date filter
2. Grid/List View for the data
3. Export option

### Date Filter
Here you can set the data to filter according to a specified date range. It is by default set to from the 1st of the current month up till the current day.

### Grid/List View for the data
Different Views for the data.

In Grid View the data will be displayed as follows: 

![Screenshot_23](https://user-images.githubusercontent.com/67701001/196268869-609cf748-8b3c-439b-87b6-60887b194d55.png)

In List View the data will be displayed as follows: 

![Screenshot_24](https://user-images.githubusercontent.com/67701001/196269377-ac3ce9cb-cbd8-4bfb-a192-440f4e32442c.png)

### Export option
When you click on this button the data between the selected dates will be exported to a CSV file and you will be prompt to download it.



