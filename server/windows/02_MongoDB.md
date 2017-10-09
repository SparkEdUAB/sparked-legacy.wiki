# MONGODB

[More Info](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows/)

## Determine Windows Version

1.  Open `Command Prompt` or `Powershell`
2.  To find out the windows version: `wmic os get caption`
3.  To find out the widows architecture: `wmic os get osarchitecture`

## Installing MongoDB

1.  Download MongoDB for Windows from: [MongoDB Download Link](https://www.mongodb.com/download-center#community) <br/>
    Download the correct version for your OS and architecture.
2.  Locate the downloaded MongoDB `.msi` file, typically located in the `Downloads` folder.
3.  Double click the `.msi` file.
4.  Follow instructions to install.

### Unattended Installation

If needed, you can also perform an Unattended Installation of MongoDB with the following steps:

1.  Download MongoDB for Windows
2.  Press the `Win` key, type `cmd` and press `Ctrl + Shift + Enter` to run Command Prompt as Administrator.
3.  In the Command Prompt, change to the directory with the MongoDB `.msi` installation file.
4.  Install MongoDB in Command Prompt: 

```
msiexec.exe /q /i mongodb-win32-x86_64-2008plus-ssl-3.4.7-signed.msi INSTALLLOCATION="C:\Program Files\MongoDB\Server\3.4.7\" ADDLOCAL="all"
```

Change the <mongodb....msi> file to what you have downloaded. You can specify the installation location by changing the `INSTALLATION` value.

## Run MongoDB

MongoDB requires a data directory to store all data. The default data directory path is the absolute path `\data\db` on the drive from which you start MongoDB.

1.  Open `Command Prompt`
2.  Create the folder by running: `md \data\db`
3.  Create a folder for log files: `md \data\log`
4.  You can specify an alternate path for data files by using the `--dbpath` option to mongo.exe: `"C:\Program Files\MongoDB\Server\3.4\bin\mongod.exe" --dbpath d:\test\mongodb\data`
    <br />If your path includes spaces, enclose the entire path in double quotes.


## Start MongoDB

*Note:* Make sure Windows has the latest updates

1.  To start MongoDB, run `mongod.exe`.
2.  To run using Command Prompt: `"C:\Program Files\MongoDB\Server\3.4\bin\mongod.exe"` <br />
    The `waiting for connections` message in the console means that the mongod.exe is running successfully. <br />
    Depending on the security level of your system, Windows may pop up a `Security Alert` dialog box about blocking 'some features'. <br />
    All users should select `Private Networks, such as my home or work network` and click `Allow access`. <br />
    [More Info](https://docs.mongodb.com/manual/security/)
    
## Connect to MongoDB

1.  To connect to MongoDB, run `mongo.exe`
2.  To connect to MongoDB using Command Prompt, run the following command: `"C:\Program Files\MongoDB\Server\3.4\bin\mongo.exe"`

## Configure a Windows Service for MongoDB
[More Info](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows/#configure-a-windows-service-for-mongodb-community-edition)

1.  Press `Win` key, type `cmd` and press `Ctrl + Shift + Enter` to run the Command Prompt as Administrator
2.  Make sure the directories needed are created: `md \data\db` and `md \data\log`
3.  Create a configuration file: `echo > "c:\Program Files\MongoDB\Server\3.4\mongod.cfg"`
4.  Go to file location: `"c:\Program Files\MongoDB\Server\3.4\mongod.cfg"`
5.  Open `mongod.cfg` using `Notepad++` or your preferred text editor and add:

Make sure you use spaces and not tabs.

```
    systemLog:
     destination: file
     path: "c:\\data\\log\\mongod.log"
    storage:
     dbPath: "c:\\data\\db"
```

6.  Install the MongoDB service: `"C:\Program Files\MongoDB\Server\3.4\bin\mongod.exe" --config "C:\Program Files\MongoDB\Server\3.4\mongod.cfg" --install`
7.  Start the MongoDB service: `net start MongoDB`
8.  Stop the MongoDB service: `net stop MongoDB`
9.  To remove the MongoDB service, only if needed: `"C:\Program Files\MongoDB\Server\3.4\bin\mongod.exe" --remove`

You can also manually create a Windows Service by following the instructions on the [MongoDB Site](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows/#manually-create-a-windows-service-for-mongodb-community-edition).


*Note:* If you encounter an error with `api-ms-win-crt-runtime-l1-1-0.dll` missing when starting mongod, be sure to install the latest windows updates.

### Creating MongoDB User / Securing the database:
[More Info](https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-mongodb-on-ubuntu-16-04)

1.  Connect to Mongo shell: `mongo`
2.  Connect to admin database: `use admin`
3.  Create user:

`db.createUser ( { user: “<username>”, pwd: “<password>”, roles: [ { role: “userAdminAnyDatabase”, db: “admin” } ] } )`

    a.  It will output successful when done.
4.  To exit: `exit` and press Enter

### Verifying the Administrative User’s Access:

1.  Connect as the admin: `mongo –u <username> -p --authenticationDatabase admin`
2.  Enter password for admin account and Enter.
3.  To see the databases: `show dbs`
    a.  It should show you the list of databases
4.  Exit: `exit` and press Enter.

## Enable MongoDB Authentication:

*Note:* MongoDB Authentication is not required, but it is highly recommended.

1.  Open configuration file with a text editor: `C:\Program Files\MongoDB\Server\3.4\mongod.cfg`
2.  Add a security section with the following content:
```
    . . .
    security:
      authorization: "enabled"
    . . .
```
3.  Stop the MongoDB service: `net stop MongoDB`
4.  Start the MongoDB service: `net start MongoDB`
5.  If MongoDB fails to start, restart the server.

### To verify authentication:

1.  Connect to Mongo shell: `"C:\Program Files\MongoDB\Server\3.4\bin\mongo.exe"`
2.  Test access: `show dbs`
    a.  The output should have an error with listDatabases failed.
3.  Type: `exit` and Enter

### Create User/Database for the Program

1.  Connect to the Mongo shell using admin account: `"C:\Program Files\MongoDB\Server\3.4\bin\mongo.exe" –u <username> -p --authenticationDatabase admin`
2. Enter password for admin
3. Create database <mydb>: `use <mydb>`
4. Create user for database: `db.createUser( { user: “<username>”, pwd: “<password>”, roles: [ { role: "dbOwner", db: "<mydb>" } ] } )`
5. Exit: `exit` and press Enter
6. Verify that you can connect to the new database with the new user account.

Now that MongoDB is installed you'll want to install [Node.js and IISnode](server/windows/03_NodeJS).
