## WINDOWS AND APPLICATION USER ACCOUNT

### Install Microsoft Windows Server 2008

*Note:* Make sure you're using Service Pack 2 or preferably Microsoft Windows Server 2008 R2

1.  Insert `Windows Server Disc`
2.  Follow the installation instructions
3.  Setup the administrator account and password
4.  Make sure to run Windows updates
5.  Make sure to install .NET Framework at least `3.5` and/or `4.5`

### Create Application User account

#### If Server is not on a domain

1.  Click on `Start`
2.  Click on `User Accounts`
3.  Click on `Manage Another Account`
4.  Click on `Create a new account`
5.  Provide the account name, e.g. SparkEd
6.  Choose `Standard User`
7.  Click on `Create Account`

##### Add Application Account Password

1.  Click on new account: `<SparkEd>`
2.  Click on `Create a password`
3.  Type in new password and confirm
4.  Type a password hint in case you forget
5.  Click on `Create password`

#### If Server is on the Domain, to add a local account

1.  Click on `Start`
2.  Click on `Control Panel`
3.  Click on `User Accounts`
4.  Click on `Manage User Accounts`
5.  Enter the Administrator's credentials if prompted
6.  Click on `Advanced Tab`
7.  Click on `Advanced`
8.  Click on `Users`
9.  Click on `Action` then `New User`...
10. Setup New User and Passwords

*Note:* Make sure the Firewall is turned on

## MONGODB

[More Info](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows/)

#### Determine Windows Version

1.  Open `Command Prompt` or `Powershell`
2.  To find out the windows version: `wmic os get caption`
3.  To find out the widows architecture: `wmic os get osarchitecture`

### Installing MongoDB

1.  Download MongoDB for Windows from: [MongoDB Download Link](https://www.mongodb.com/download-center#community) <br/>
    Download the correct version for your OS and architecture.
2.  Locate the downloaded MongoDB `.msi` file, typically located in the `Downloads` folder.
3.  Double click the `.msi` file.
4.  Follow instructions to install.

#### Unattended Installation

1.  Download MongoDB for Windows
2.  Press the `Win` key, type `cmd` and press `Ctrl + Shift + Enter` to run Command Prompt as Administrator.
3.  In the Command Prompt, change to the directory with the MongoDB `.msi` installation file.
4.  Install MongoDB in Command Prompt:

```
msiexec.exe /q /i mongodb-win32-x86_64-2008plus-ssl-3.4.7-signed.msi INSTALLLOCATION="C:\Program Files\MongoDB\Server\3.4.7\" ADDLOCAL="all"
```

Change the <mongodb....msi> file to what you have downloaded. You can specify the installation location by changing the `INSTALLATION` value.

### Run MongoDB

MongoDB requires a data directory to store all data. The default data directory path is the absolute path `\data\db` on the drive from which you start MongoDB.

1.  Open `Command Prompt`
2.  Create the folder by running: `md \data\db`
3.  Create a folder for log files: `md \data\log`
4.  You can specify an alternate path for data files by using the `--dbpath` option to mongo.exe: `"C:\Program Files\MongoDB\Server\3.4\bin\mongod.exe" --dbpath d:\test\mongodb\data`
    <br />If your path includes spaces, enclose the entire path in double quotes.


### Start MongoDB

*Note:* Make sure Windows has the latest updates

1.  To start MongoDB, run `mongod.exe`.
2.  To run using Command Prompt: `"C:\Program Files\MongoDB\Server\3.4\bin\mongod.exe"` <br />
    The `waiting for connections` message in the console means that the mongod.exe is running successfully. <br />
    Depending on the security level of your system, Windows may pop up a `Security Alert` dialog box about blocking 'some features'. <br />
    All users should select `Private Networks, such as my home or work network` and click `Allow access`. <br />
    [More Info](https://docs.mongodb.com/manual/security/)


### Connect to MongoDB

1.  To connect to MongoDB, run `mongo.exe`
2.  To connect to MongoDB using Command Prompt, run the following command: `"C:\Program Files\MongoDB\Server\3.4\bin\mongo.exe"`


If you are running .NET applications, click for [more info](https://docs.mongodb.com/ecosystem/drivers/csharp/)

### Configure a Windows Service for MongoDB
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

1.	Connect to Mongo shell: `mongo`
2.	Connect to admin database: `use admin`
3.	Create user:

`db.createUser ( { user: “<username>”, pwd: “<password>”, roles: [ { role: “userAdminAnyDatabase”, db: “admin” } ] } )`

    a.	It will output successful when done.
4.	To exit: `exit` and press Enter

### Restart MongoDB

1.  Stop the MongoDB service: `net stop MongoDB`
2.  Start the MongoDB service: `net start MongoDB`

### Verifying the Administrative User’s Access:

1.	Go to: `C:\Program Files\MongoDB\Server\3.4\bin`
2. Connect as the admin: `mongo –u <username> -p --authenticationDatabase admin`
3.	Enter password for admin account and Enter.
4.	To see the databases: `show dbs`
    a.	It should show you the list of databases
5.	Exit: `exit` and press Enter.

## Node.js

[More Info](https://admin-ahead.com/blog/node-js-installation-windows-2008-r2-server/)

### Install Node.js

1.  Download Node.js from [NodeJS Download](https://nodejs.org/en/download/)
2.  Follow the instructions
3.  Navigate to `C:\Program Files\` and copy the folder called `nodejs` and paste it into `C:\Program Files (x86)`
    <br />This will avoid the 32-bit/64-bit confusion.

### Install Git  

1.  Download git from [Git Download](https://git-for-windows.github.io/)
2.  Follow instructions

### Install IISNode
#### Make sure .NET 3.5 and 4.x are installed and started.

1.  Open `Server Manager`
    * Go to `Start`, `All Programs`, `Administrative Tools`
    * Select `Server Manager`
2.  [Install IIS](https://technet.microsoft.com/en-us/library/cc771209.aspx) if not already installed.
3.  Enable .NET 3.5.1 in the `Add Features Wizard`
    * In the `Server Manager`, right click on `Features` and select `Add Features`
    * Check .NET Framework 3.5.1
    * Click `Add Required Features` in the `Add Features Wizard` dialog, if it appears
    * Click `Next`
    * Click `Install`
    * When the installation is complete, click `Close`

*Note:* You can disable IE Enhanced Security Configuration by doing the following:

1.  Open `Server Manager`
2.  Under Security Information, on the right, click on `Configure IE ESC`
3.  Set the settings for Administrators to `Off`
4.  Click `OK`

#### Now Install IISNode

1.  Go to [IISNode Installation](https://github.com/tjanczuk/iisnode)
2.  Scroll down till you see `Installing for IIS 7.x/8.x` and click on `x64` to download the msi
3.  Accept and follow instructions

#### Verify whether IISNode is installed correctly or not.

1.  Make sure you have `Default Web Site` in your IIS
    * If not, create it from IIS by right clicking on the `Site>Create a new site` and follow this [instructions](https://support.microsoft.com/en-us/help/323972/how-to-set-up-your-first-iis-web-site)
2.  From the administrative command prompt run:

```
    c:\>cd "Program Files\iisnode"
    c:\Program Files\iisnode>setupsamples.bat
```

3.  Upon running that and pressing `Enter` where asked, the following similar output should be seen:

```
    Press ENTER to continue or Ctrl-C to terminate.
    Press any key to continue . . .
    Ensuring IIS_IUSRS group has full permissions for “C:\Program Files\iisnode\www”
    …
    processed file: C:\Program Files\iisnode\www
    Successfully processed 1 files; Failed processing 0 files
    …success
    Ensuring the “Default Web Site/node” is removed if it exists…
    ERROR ( message:Must use exact identifier for APP object with verb DELETE. )
    …success
    Creating IIS site “Default Web Site/node” with node.js samples…
    APP object “Default Web Site/node” added
    VDIR object “Default Web Site/node” added
    …success
    INSTALLATION SUCCESSFUL. Check out the samples at http://localhost/node.
    Press any key to continue . . .
    C:\Program Files\iisnode>
```

4.  Now go back to IIS, you should see that there is a new website called `node` which has been added.
5.  Go to your browser and type `http://localhost/node/`, you should see the following:

```
    hosting node.js applications in IIS since 2011
    samples demonstrating basic features of hosting node.js applicatons in IIS 7.x

    ...
```

### Install IIS URL Rewrite Extension

1.  Go to [download link](https://www.iis.net/downloads/microsoft/url-rewrite)
2.  Click on `Install this extension`
3.  Run the installer, click `Install`, then `I Accept`
4.  Click `Finish` then `Exit`

### Install Meteor
[More Info](https://forums.meteor.com/t/one-deployment-method-for-a-meteor-application-on-windows/13928)

1.  Go to [meteor download page](https://wwww.meteor.com/install) and download the meteor installer
2.  Double click on the installer and follow the instructions to install
3.  You can create a meteor developer account, I decided to skip for this guide.
4.  Click `Close`
5.  Right Click on `Computer`, the click on `Properties`
6.  Click on `Advanced system settings`
7.  Click on `Environmental Variables`
8.  Edit the `PATH` variable by removing the ending `\` on the meteor path
    <br />Before: `c"\Users\<username>\AppData\Local\.meteor\`
    <br />After: `c"\Users\<username>\AppData\Local\.meteor`
9.  Click `OK` and `OK` and finally `OK`

### Install Visual Studio Community

1.  Go to [visual studio community download page](https://www.visualstudio.com/downloads) and download the community edition
    <br />According to [meteor forums](https://forums.meteor.com/t/one-deployment-method-for-a-meteor-application-on-windows/13928)
    it is needed for command line build tools.
2.  Double click on the installer and follow instructions

### Install Python 2.7.x
#### Python is needed as part of the building Fibers

1.  Download Python 2.7.x from [python download](https://www.python.org/downloads/) 3.x is not supported
2.  Customize Python and select `Add python.exe to Path` on the `Customize Python 2.7.x` dialog box
3.  Click `Next`

#### Install node-gyp
[More Info](https://github.com/nodejs/node-gyp/wiki/Updating-npm%27s-bundled-node-gyp)

1.  On command prompt: `npm install -g which`
2.  Run: `which node`
3.  Cd into the directory that `node.exe` is contained: `cd "C:\Program Files\nodejs\node_modules\npm"`
4.  Run: `npm install -g node-gyp@latest`

### Install demeteorizer

1.  Open command prompt
2.  Run: `npm install -g demeteorizer`
    <br />This makes the app node 'neutral'

## SPARKED USER
#### Log in as SparkEd Regular User

### Begin Using MongoDB / Setup MongoDB module for Node.js
#### Before deploying MongoDB in a production environment, please consider click on [Production Notes](https://docs.mongodb.com/manual/administration/production-notes/)
#### Getting started using MongoDB
[More Info](https://docs.mongodb.com/v3.4/tutorial/getting-started/#insert-documents)

1.  Make sure the MongoDB service is started, Open Command Prompt: `cd "c:\Program Files\MongoDB\Server\3.4\bin"`
2.  Run the following command to start the mongo shell: `mongo`
3.  Select a Database: `db`
4.  Show list of databases: `show dbs`
5.  Switch to a new database, you can change `<db_name>` to you specifications: `use <db_name>`
6.  Confirm that your session has the `<db_name>` database as context: `db`
    <br />This will display the name of your new database as context
7.  To display Mongo help: `help`

#### Create a collection and insert documents and files click [create collection](https://docs.mongodb.com/v2.6/tutorial/getting-started/)

### Clone Repository for the ManoAp

1.  Open Command Prompt, make sure you are in the root directory or the directory where you want to contain the application.
2.  Create new directory: `mkdir SparkEd`
3.  Cd into the directory: `cd SparkEd`
4.  Clone the git repository: `git clone https://gitlab.cs.uab.edu/cfilby/manoap.git`

### Build application

#### Allow Firewall traffic

1.  Click on `Start`
2.  Type `Firewall` and open windows firewall
3.  Create a new rule to allow traffic to the port used.


### Perform Demeteorizer on Application / Build Application

1.  Open `Command Prompt` as administrator
2.  Run demeteorizer on application: `demeteorizer -o c:\SparkEd\manoap`
    <br />If you encounter an error that `Cannot find the module meteor.js`:
    * Go to `C:\Users\<username>\AppData\Roaming\npm` and rename `meteor` and `meteor.cmd` to `old.meteor` and `old.meteor.cmd`
    * Run `demeteorizer -o c:\SparkEd\manoap` again
    <br />If you encounter an error saying `You are not in a Meteor project directory`
    * Run `meteor install` in the application directory
    * Run `demeteorizer -o c:\SparkEd\manoap`
3.  Cd into the `server` directory of the application: `cd c:\SparkEd\manoap\bundle\programs\server`
4.  Install npm: `npm install`

### Setup the application in IIS Manager

1.  Go to start
2.  Type in `IIS`
3.  Select `Internet Information Services (IIS) Manager`
4.  Collapse the Server name then collapse sites, make sure you have the `Default Site`, if not, create it
5.  Right Click on `Sites` then `Add New Site`
6.  Enter the site name
7.  Set the `Physical Path` to the site root directory
8.  Set Port to the desired open Port
9.  Click ok, the site should be start automatically, if not, start the site.
10. Test to see if it is working by searching in your browser for: `http://localhost:<port_number>`

### Create a web.config file in the root of the application directory

1.  Open `Command Prompt`
2.  Cd to the root directory of the application
3.  Run: `touch web.config`
4.  Open the file using Notepad++ or your preferred text editor
5.  Edit the `web.config` file to look like the following

```
<configuration>
    <appSettings>
        <add key="MONGO_URL" value="mongodb://<user_name>:<password>@localhost:27017/<db_name>" />
        <add key="ROOT_URL" value="http://localhost" />
    </appSettings>
    <system.webServer>
        <handlers>
            <add name="iisnode" path="bundle/main.js" verb="*" modules="iisnode" />
        </handlers>
        <rewrite>
            <rules>
                <rule name="ManoApp">
                    <match url="/*" />
                    <action type="Rewrite" url="bundle/main.js" />
                </rule>
            </rules>
        </rewrite>
    </system.webServer>
</configuration>
```

#### Test the application if running: `http://localhost:<port_number>`
