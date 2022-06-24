# Introduction

This page provides a step-by-step guide on what to do when the database schema changes.

# Development Frontend

Our Frontend is based on BlazorBoilerplate which uses a MS SQL database. In case of schema changes of said database, the old database must be migrated or completely wiped to be set up again by BlazorBoilerplate.

We will use the wipe approach as there might be breaking changes in the schema, which are easier applied by wiping and setting the database up anew.

Visual Studio offers a built-in tool to access the local database. You can open it by searching for "SQL server" in the top search bar. One result should be the **SQL Server-object-explorer**. This will open in a new tab on the left.

![image](https://user-images.githubusercontent.com/79153884/175065624-1d9540e0-2912-4421-b89e-99f08350dd57.png)

Click on the connect to new database Icon **1**. This will open a new connect panel which will request you to select your database. Open up the **local** section. This will show all locally available SQL server instances. In case you let Visual Studio do everything out of the box, you will only have the **MSSQLLocalDB** **2** instance. If you had to manually install a new MS Sql server instance you should use the labeled as **xxx\SQLEXPRESS** **2**.

After selecting the correct database you can leave the rest as is and press connect **3**. If the SQL Server section doesn't display the **BlazorBoilerplate** database, you might need to refresh the SQL Server section **4**. 
To delete the database simply right-click and press delete.

When you restart the frontend, it will automatically set up a new database.

It is recommended to also completely wipe MongoDB (used by the backend). We use OMA-ML ids that are linked in the frontend. After a MongoDB wipe the frontend will create new default users with new ids. Therefore leads to dead links within MongoDB.

# Docker

When running OMA-ML using docker compose you need to delete the database volumes to reset it back.

Using docker desktop you can simply go into the volumes section, select metaautoml_mongodata and metaautoml_dbdata then delete them.
When starting docker compose again it will automatically recreate the required databases.

![image](https://user-images.githubusercontent.com/79153884/175520445-1db75ef8-6e24-490c-bf77-3cad4d805094.png)

It is not required but you can also delete every other volume beginning with metaautoml_* since after a database wipe dead files may live on other volumes.
