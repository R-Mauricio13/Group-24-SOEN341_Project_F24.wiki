# Step 1: Download the TechStack
Download 

* IDE (e.g. Visual Studio Code)

* Git

* NodeJS/NPM

* MySQL Workbench 8.0

# Step 2: Branch the Git Repository
1. Clone Git Repository

![](https://github.com/R-Mauricio13/Group-24-SOEN341_Project_F24/blob/main/Wiki%20Images/Run%20App/GitClone.png)

2. Open IDE --> open the project folder --> use the terminal command cd to change directory to the server folder

![](https://github.com/R-Mauricio13/Group-24-SOEN341_Project_F24/blob/main/Wiki%20Images/Run%20App/Change_Directory_Server_Folder.png)

3. Use “git checkout #” where '#' is replaced by the branch name to get onto an existing branch with the base code done

![](https://github.com/R-Mauricio13/Group-24-SOEN341_Project_F24/blob/main/Wiki%20Images/Run%20App/Git_Checkout.png)

4. Use git checkout -b “Insert new branch name” to branch off an existing branch to work on your own issue

![](https://github.com/R-Mauricio13/Group-24-SOEN341_Project_F24/blob/main/Wiki%20Images/Run%20App/Git_Checkout_Branch.png)

# Step 3: Create a Schema and Update .env File

1. Open MySQL Workbench 8.0

![](https://github.com/R-Mauricio13/Group-24-SOEN341_Project_F24/blob/main/Wiki%20Images/Run%20App/Open_MySQL.png)

2. Use the left icon to create a new database schema

![](https://github.com/R-Mauricio13/Group-24-SOEN341_Project_F24/blob/main/Wiki%20Images/Run%20App/Database_Schema.png)

3. In the IDE, modify the .env file’s values DB_HOST, DB_USER, DB_PASSWORD, DB_NAME to match the ones on your MySQL

![](https://github.com/R-Mauricio13/Group-24-SOEN341_Project_F24/blob/main/Wiki%20Images/Run%20App/Modify_ENV_File.png)

4. In the terminal, run “npm install” and “node server.js” while in the server folder

![](https://github.com/R-Mauricio13/Group-24-SOEN341_Project_F24/blob/main/Wiki%20Images/Run%20App/NPM_Install_Node_ServerJs.png)

5. Open a separate terminal --> run the command npm install in both the server folder and client --> run npm start in the client folder

![](https://github.com/R-Mauricio13/Group-24-SOEN341_Project_F24/blob/main/Wiki%20Images/Run%20App/NPM_Client.png)

The homepage should automatically open on the browser (localhost:3000/)