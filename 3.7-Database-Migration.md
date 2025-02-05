# Database Migration Guide
Due to changes to the MongoDB schema in commit [deda0d9](https://github.com/hochschule-darmstadt/MetaAutoML/commit/deda0d99a17c7b5723042329d3a34417d2d23306), the database has to be migrated to a new schema. The new schema adds a dataset_id field to the Models collection. This migration is only needed if your databases were created before said commit. All databases created by the application after the commit are already created with the correct schema.

To ease the migration, a python script is provided [here](https://github.com/hochschule-darmstadt/MetaAutoML/blob/main/controller/migration/migrate_database.py).

## How to use the python script

### Before you start
While the script creates a backup database, it is only a best effort backup. Always make a proper backup of the database before running the script. More information on making a proper backup can be found [here](https://www.mongodb.com/docs/manual/tutorial/backup-and-restore-tools/).

### What it does
First, the script will try to create a backup of all collections, indexes and views. While this should backup all the data, it is still recommended to do a proper backup.
Depending on the configuration, the script will run the following operations on either the production or backup database.
The script will find the corresponding dataset id for each model and add it to the models' collection.
It will also create new indexes on all the collections in the database

### Script configuration
To use the script, you will have to update the following configuration variables at the top of the script:
* **SERVER_URL** - This is the connection string used to connect to the MongoDB instance
* **USER_ID** - The ID of a user for whom the migration should be done --> this corresponds to a database name
* **MODE** - PROD or TEST (PROD will apply changes to the original database, TEST will apply changes to the backup database)

Since the application creates a database for each user, the script will have to be run for each individual user, as it only migrates one database/user at a time. Running the script for each user is mandatory for the application to work properly.

### Run the script
Navigate to `controller/migration/` and run the following command: `python migrate_database.py`

> Note: You may need to create a venv and install dependencies.