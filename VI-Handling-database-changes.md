# Introduction

This guide shows step by step what to do when the database schema changes.

# Frontend

Our Frontend is based BlazorBoilerplate which uses a MS SQL database. In case of Schema changes of said database, the old database must be migrated or completely wiped to be set up again by BlazorBoilerplate.

Currently, we will use the wipe approach as we might have breaking changes in the schema, which are easier applied by wiping and setting the database up anew.

Visual Studio offers a built-in tool to access the local database, you can open it by searching for "SQL server" in the top search bar. One result should be the **SQL Server-object-explorer**. Which will open in a new tab on the left.

![image](https://user-images.githubusercontent.com/79153884/175065624-1d9540e0-2912-4421-b89e-99f08350dd57.png)

Click on the connect to new database Icon **1**, this will open a new connect panel which will request you to select your database. Open up the **local** section. This will show all locally available SQL server instances. In case you let Visual Studio do everything out of the box, you will only have the **MSSQLLocalDB** **2** instance. If you had to manually install a new MS Sql server instance you should use the labeled as **xxx\SQLEXPRESS** **2**.

After selecting the correct one you can leave the rest as is, and press connect **3**. If the SQL Server section doesn't display the **BlazorBoilerplate** database, you might need to refresh the SQL Server section **4**. 
To delete the database simply right-click and press delete.

When you restart the frontend, it will automatically set up a new database.

It is recommended to also completely wipe the mongoDB which the backend uses, as we use OMA-ML ids that are linked in the frontend. After a DB wipe the frontend will create new default users with new ids. Therefor leading to dead links within MongoDB.
