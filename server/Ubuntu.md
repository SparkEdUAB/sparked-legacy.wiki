## UBUNTU AND APPLICATION USER ACCOUNT

### Install Ubuntu 16.04 LTS Server:

1.	Download Ubuntu 16.04 LTS Server ISO from [ubuntu.com](https://www.ubuntu.com/download/server).
2.	Burn the ISO to disk or flash drive
3.	Boot the computer from the disk or flash drive
4.	Follow the on-screen instructions through to install.

### Create Application User account:
[More Info](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-16-04)

This is the user account we'll use to run the SparkEd NodeJS Service. Most software will need to be installed on the root account.

1.	Login into server as root: `ssh root@<server_ip_address>`
2.	Add user: `adduser <username>`
3.	Set and confirm password:
```
    a.	Set password prompts:
    b.	Enter new UNIX password:
    c.	Retype new UNIX password:
    d.	passwd: password updated successfully
```
4.	Setup new user’s info:
```
    User information prompts:
    a.	Changing the user information for username
    b.	Enter the new value, or press ENTER for the default
        i.	    Full Name []:
        ii.	    Room Number []:
        iii.	Work Phone []:
        iv.	    Home Phone []:
        v.	    Other []:
    c.	Is the information correct? [Y/n]
```
# Setup Basic Firewall:
Recommended and secure setting for all applications that will be used only internally.

1.	To see the application registered with UFW: `sudo ufw app list`

    a.	OpenSSH in our case

2.	Allow OpenSSH: `sudo ufw allow OpenSSH`
3.	Enable Firewall: `sudo ufw enable`
4.	Check ufw (Firewall) Status: `sudo ufw status`

### Update libraries and packages:

1.	Type: `sudo apt-get update; sudo apt-get upgrade`

## MONGODB

### Adding MongoDB to the repository:
[More Info](https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-ubuntu-16-04)

1.	Adding MongoDB to repository:

    a.	Import Key for MongoDB: `sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv EA312927`
    
    b.	Enter sudo password.
    
    c.	Add MongoDB repository details to apt: 
    
    `echo "deb http://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.2.list`
    
    d.	Update apt-get: `sudo apt-get update`

### Installing and Verifying MongoDB:

1.	Install MongoDB: `sudo apt-get install -y mongodb-org`
2.	Create a unit file describing the service: `sudo nano /etc/systemd/system/mongodb.service`
3.	Paste in the following content then save and close file:
```
    /etc/systemd/system/mongodb.service
    [Unit]
    Description=High-performance, schema-free document-oriented database
    After=network.target

    [Service]
    User=mongodb
    ExecStart=/usr/bin/mongod --quiet --config /etc/mongod.conf

    [Install]
    WantedBy=multi-user.target
```
4.	To save and close:

    a.	`Ctrl + x` to exit

    b.	`Y` to save

    c.	Enter to complete the process

5.	Start the newly created service: `sudo systemctl start mongodb`
6.	Make sure that MongoDB starts automatically at reboot: `sudo systemctl enable mongod`
7.	Check MongoDB status to verify its running: `sudo systemctl status mongodb`

### Creating MongoDB User / Securing the database:
[More Info](https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-mongodb-on-ubuntu-16-04)

1.	Connect to Mongo shell: `mongo`
2.	Connect to admin database: `use admin`
3.	Create user: 

`db.createUser ( { user: “<username>”, pwd: “<password>”, roles: [ { role: “userAdminAnyDatabase”, db: “admin” } ] } )`

    a.	It will output successful when done.
4.	To exit: `exit` and press Enter

### Enable MongoDB Authentication:
#### MongoDB Authentication is not required, but it is recommended.

1.	Open configuration file: `sudo nano /etc/mongod.conf`
2.	In the #security section, remove the # in front of security to enable the stanza. Press enter at the end of security and type: `authorization: “enabled”`
3.	It should look like:
```
    mongodb.conf
    . . .
    security:
      authorization: "enabled"
    . . .
```
4.	Restart MongoDB: `sudo systemctl restart mongod`
5.	Check status: `sudo systemctl status mongod`
6.	If MongoDB failes to start, restart the server.

#### To verify authentication:

1.	Connect to Mongo shell: `mongo`
2.	Test access: `show dbs`
    a.	The output should have an error with listDatabases failed.
3.	Type: `exit` and Enter

#### Verifying the Administrative User’s Access:

1.	Connect as the admin: `mongo –u <username> -p --authenticationDatabase admin`
2.	Enter password for admin account and Enter.
3.	To see the databases: `show dbs`
    a.	It should show you the list of databases
4.	Exit: `exit` and press Enter.

#### Create User/Database for the Program

1.  Connect to the Mongo shell using admin account: `mongo –u <username> -p --authenticationDatabase admin`
2.  Enter password for admin
3.  Create database <mydb>: `use <mydb>`
4.  Create user for database: `db.createUser( { user: “<username>”, pwd: “<password>”, roles: [ { role: "dbOwner", db: "<mydb>" } ] } )`
5.  Exit: `exit` and press Enter

### Adjust / Setup Firewall to allow external connections (Optional):

This is not recommended or required unless your MongoDB Service is hosted separately from your NodeJS service. 

*Warning:* Enabling this will expose your MongoDB database to the entire network! Without authentication enabled your data will not be safe. 

The firewall is set to only allow OpenSSH which is what you need.

1.	To allow MongoDB on its default port of 27017: `sudo ufw allow 27017`
2.	To allow MongoDB access by another server: `sudo ufw allow from <your_other_server_ip_address>/32 to any port 27017`
3.	Verify change in status: `sudo ufw status`

    You should see traffic to port 27017 allowed.

## NODE.JS AND NODE SERVICE SETUP

### Installing NodeJS
[More Info](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-node-js-application-for-production-on-ubuntu-16-04)

1.	Make sure you are in your home directory: `cd ~`
2.	Install the NodeSourcePPA to get access to it’s contents: `curl –sL https://deb.nodesource.com/setup_6.x -o nodesource_setup.sh`
    If you receive: -bash: curl: command not found
    a.  Update repository: `sudo apt-get update`

    b.  Install curl: `sudo apt-get install curl`

3.	Inspect script content: `nano nodesource_setup.sh`

4.	Run script under sudo: `sudo bash nodesource_setup.sh`

    a.	This adds the NodeSourcePPA to the configuration and the local package cache and will be updated automatically.

5.	Install NodeJS and npm: `sudo apt-get install nodejs`
6.	Make all npm packages to work: `sudo apt-get install build-essential`
7.	Do you want to continue: `Y`

### Install PM2, process manager for Node.js applications

1.	Install PM2 on server: `sudo npm install –g pm2`
2.	To see more on pm2 visit [More Info](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-node-js-application-for-production-on-ubuntu-16-04)

## NGINX and REVERSE PROXY SERVER

### Installing Nginx
[More Info](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-16-04)

1.	Update apt-get: `sudo apt-get update`
2.	Install Nginx: `sudo apt-get install nginx`
3.	Do you want to continue: `Y`
4.	Add Nginx to Firewall:
    
    a.	List of all apps that ufw knows: `sudo ufw app list`

        i.	You should see a list of application profiles including Nginx
    
    b.	If SSL is not configured, we only need to allow traffic on port 80 which is Nginx HTTP (Nginx HTTPS is port 443 [
    TLS/SSL encrypted]): `sudo ufw allow ‘Nginx HTTP’`
    
    c.	Verify status: `sudo ufw status`
    
        i.	You should see HTTP traffic allowed.

### Check the webserver

1.	Check Nginx webserver: `systemctl status nginx`
    
    a.	Ngnix should be active

2.	Test Nginx by typing in your browser: `http://<server_ipaddress>`
    
    a.	You should get a Welcome to nginx! Page

### Manage Nginx

Here are some common commands used when managing nginx:

* Stop webserver: `sudo systemctl stop nginx`
* Start webserver: `sudo systemctl start nginx`
* Restart webserver: `sudo systemctl restart nginx`
* Reload without dropping connections: `sudo systemctl reload nginx`
* To stop Nginx from starting at boot time: `sudo systemctl disable nginx`
* To re-enable Nginx to start at boot time: `sudo systemctl enable nginx`

### Secure Nginx with Let’s Encrypt (TLS/SSL)

_Note:_ This is not recommended for low connectivity deployments. Let's Encrypt Frequently renews it's SSL Certificate. 

1. [More Info](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-16-04)
    a.	This will work with a specified domain and then we can add Nginx Full to the ufw and not only Nginx HTTP


### Setup Nginx as Reverse Proxy

1.  Using the sudo account: `sudo nano /etc/nginx/sites-available/default`
2.  Add the following lines:

```
####   # For security-by-obscurity: stop displaying nginx version
    server_tokens off;
    set_real_ip_from <server_ip_address>;
    set_real_ip_from 127.0.0.1;

####   # This section is needed to proxy web-socket connections
    map $http_upgrade $connection_upgrade {
        default upgrade;
        ''      close;
    }

    upstream <app_name> {
        server 127.0.0.1:8080;
    }

    server {
        listen 80 default_server;
        listen [::]:80 default_server ipv6only=on;

####   # These two lines, root and index are irrelevant, add index.php to the index if you are using PHP
        root /usr/share/nginx/html;
        index index.html index.htm index.nginx-debian.html;

####   # Put your domain name
        server_name <your_domain>;

        access_log /var/log/nginx/meteor.access.log;
        error_log  /var/log/nginx/meteor.error.log;

        proxy_buffers 4 256k;
        proxy_buffer_size 128k;

####   # Type this within the location stanza
        location \ {
            proxy_pass http://localhost:8080;
            proxy_http_version 1.1;

            proxy_set_header    Upgrade         $http_upgrade;
            proxy_set_header    Connection      $connection_upgrade;
            proxy_set_header    Host            $host;
            proxy_cache_bypass                  $http_upgrade;
            proxy_set_header    X-Real-IP       $remote_addr;
            proxy_set_header    X-Forwarded-For $proxy_add_x_forwarded_for;
        }
    }
```
3.  Save the file and check if there are any errors: `sudo nginx -t`
    If it is successful...
4.  Restart nginx: `sudo service nginx restart`
5.  Check nginx status: `systemctl status nginx.service`

## Configure SparkEd Application

This step assumes you have a release build of the SparkEd application available. See the Build documentation for more information on how to create a release build for the Ubuntu environment.  

### Extract and Install Dependencies

1. Copy the Release Build archive (ex: manoap.tar.gz) into the home directory of the SparkEd user. 
2. Extract the archive with `tar -xzf manoap.tar.gz` in the directory of your choosing. 
3. Navigate to the top level directory of the extracted project (by default, this is named bundle).
4. Finally, install application dependencies by running `(cd programs/server && npm install)`

### Configure Environment Variables 

1. Create a .bash_profile file into your root: `cd ~`
2. Create file: `touch ~/.bash_profile`
3. Edit the .bash_profile file: `nano .bash_profile`
4. Add the following lines to .bash_profile:
```
    export MONGO_URL="mongodb://<mongo_username>:<mongo_password>@localhost/sparked"
    export ROOT_URL="http://<server_name/server_ip_address>
    export PORT=8080 <reserved_port>
```
5.  Protect your MongoDB credentials by changing the read permissions of .bash_profile: `chmod 600 .bash_profile`
6.  Load your new .bash_profile environment variables by sourcing .bash_profile: `. ~/.bash_profile`
7.  Cd back to the app bundle directory: `cd <app_name>/bundle`

### Run SparkEd Application 

1. Verify your application and settings by running the application directly with `node main.js` from the project directory. If you encounter any issues review the error messages and address them accordingly. The application should be accessible through `http://<server_name>:<PORT>`, where PORT is the variable defined in your .bash_profile environment variables.
2. If everything looks correct, start the application using PM2 with `pm2 start --name sparked path/to/sparked/main.js`
3. Again, verify the application is running correctly. 
4. Save the process list using `pm2 save`. This is required to restore the services on reboot. 

*Note:*
By default, PM2 will only refresh environment variables for a running process when explicitly told to do so. In newer versions of PM2 you can accomplish this by using the `--update-env` flag.

To reload the application and refresh environment variables run : `pm2 reload <app_name> --update-env`

### Add PM2 StartUp Scripts 

1. Switch to your root user (`su - <username>`)
2. Create a PM2 Startup script with the following command: `sudo pm2 startup --u <sparkeduser> --hp /home/<sparkeduser>/`

This will install a PM2 StartUp script using the default System service. By default, this service will be named `pm2-<sparkeduser>` and can be controlled using `systemctl` or `service`.

3. Now back to regular account. If you haven't already, Save current process so it will be restored on reboot: `pm2 save`
4. Verify the application isn't restarting or errored out: `pm2 status`

#### Other Useful PM2 Commands 

To view app logs run: `pm2 logs <app_name>`

To check the application list run: `pm2 list`

To stop all the applications run: `pm2 stop all`

To restart all the applications run: `pm2 restart all`

To get app info run: `pm2 info <app_name>`

To start the PM2 process monitor run: `pm2 monit`

Below are additional useful links for PM2 usage: 

* [PM2 Quick Start]((http://pm2.keymetrics.io/docs/usage/quick-start/))

* [PM2 Init Systems](http://pm2.keymetrics.io/docs/usage/startup/)

### Errors with application, application being errored:
This might help.

1.  Cd into: `<app_folder>/bundle`
2.  Start on a fresh basis: `pm2 kill`
3.  Start application: `./run.sh` 'OR' `pm2 start --name sparked main.js`
4.  Dump: `pm2 save`
5.  Kill again to test: `pm2 kill`
6.  Resurrect the app: `pm2 resurrect`
7.  Check the list if the app is running: `pm2 list`
