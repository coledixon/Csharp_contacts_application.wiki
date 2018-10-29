![Application](https://github.com/coledixon/Csharp_contacts_application/blob/master/ContactApp_app/wiki%20images/application.PNG)

## APPLICATION STEPS:

1. Run [schema steps](https://github.com/coledixon/Csharp_contacts_application/tree/master/ContactApp_db/schema) in SSMS
--------------------
SCHEMA ORDER:
* schema_tables.sql
* schema_views.sql
* schema_triggers.sql
* schema_procs.sql
* schema_user.sql
---------------------

2. Download [repo](https://github.com/coledixon/Csharp_contacts_application.git) to local machine
3. Open .sln in VS
4. Configure data connection to db_contacts (_set Connection String in App.config_)
---------------------
DATA CONNECTION:
* Set a local server connection in VS to your SSMS instance
* Right-click the database connection in VS Server Explorer
* Navigate to 'Properties'
* Ctrl+V the 'Connection String'
* Add to the App.config wrapped in the appropriate <connectionStrings> tags

![App.config](https://github.com/coledixon/Csharp_contacts_application/blob/master/ContactApp_app/wiki%20images/connectionString.PNG)

---------------------
5. Build / Run in VS.

