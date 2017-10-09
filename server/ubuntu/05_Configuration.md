# Configure SparkEd Application

This step assumes you have a release build of the SparkEd application available. See the [Build](development/Build) documentation for more information on how to create a release build for the Ubuntu environment.  

## Extract and Install Dependencies

1. Copy the Release Build archive (ex: manoap.tar.gz) into the home directory of the SparkEd user. 
2. Extract the archive with `tar -xzf <build_name>.tar.gz` in the directory of your choosing. 
3. Navigate to the top level directory of the extracted project (by default, this is named bundle).
4. Finally, install application dependencies by running `(cd programs/server && npm install)`

## Configure Environment Variables 

1. Create a .bash_profile file into your root: `cd ~`
2. Create file: `touch ~/.bash_profile`
3. Edit the .bash_profile file: `nano .bash_profile`
4. Add the following lines to .bash_profile:
```
    export MONGO_URL="mongodb://<mongo_username>:<mongo_password>@localhost/sparked"
    export ROOT_URL="http://<server_name/server_ip_address>
    export PORT=<sparked_port, default to using 8080>
```
5.  Protect your MongoDB credentials by changing the read permissions of .bash_profile: `chmod 600 .bash_profile`
6.  Load your new .bash_profile environment variables by sourcing .bash_profile: `. ~/.bash_profile`
7.  Cd back to the app bundle directory: `cd <app_name>/bundle`

*Note*: The port defined in your bash_profile should match the upstream port used in Nginx. The default port for Meteor is 8080. 

## Run SparkEd Application 

1. Verify your application and settings by running the application directly with `node main.js` from the project directory. If you encounter any issues review the error messages and address them accordingly. The application should be accessible locally through `http://<server_name>:<PORT>`, where PORT is the variable defined in your .bash_profile environment variables (Note, the port used here should match .
2. If everything looks correct, start the application using PM2 with `pm2 start --name sparked path/to/sparked/main.js`
3. Again, verify the application is running correctly. 
4. Save the process list using `pm2 save`. This is required to restore the services on reboot. 
5. If the Application is running in PM2, verify it is reachable through Nginx as well by navigating to `http(s)://<servername>:<port>` external port used in your Nginx Configuration (this will likely be 80 or 443.)

*Note:*
By default, PM2 will only refresh environment variables for a running process when explicitly told to do so. In newer versions of PM2 you can accomplish this by using the `--update-env` flag.

To reload the application and refresh environment variables run : `pm2 reload <app_name> --update-env`

## Add PM2 StartUp Scripts 

1. Switch to your root user (`su - <username>`)
2. Create a PM2 Startup script with the following command: `sudo pm2 startup --u <sparkeduser> --hp /home/<sparkeduser>/`

This will install a PM2 StartUp script using the default System service. By default, this service will be named `pm2-<sparkeduser>` and can be controlled using `systemctl` or `service`.

3. Now back to regular account. If you haven't already, Save current process list so it will be restored on reboot: `pm2 save`
4. Verify the application isn't restarting or errored out: `pm2 status`

### Other Useful PM2 Commands 

To view app logs run: `pm2 logs <app_name>`

To check the application list run: `pm2 list`

To stop all the applications run: `pm2 stop all`

To restart all the applications run: `pm2 restart all`

To get app info run: `pm2 info <app_name>`

To start the PM2 process monitor run: `pm2 monit`

Below are additional useful links for PM2 usage: 

* [PM2 Quick Start]((http://pm2.keymetrics.io/docs/usage/quick-start/))

* [PM2 Init Systems](http://pm2.keymetrics.io/docs/usage/startup/)

## Error Resolution

If you're encountering issues with the SparkEd Application, you may want to try the following steps: 

1.  Navigate into: `<app_folder>/bundle`
2.  Stop any running PM2 processes: `pm2 kill`
3.  Start the application process: `node main.js` OR `pm2 start --name sparked main.js`
4.  Dump the pm2 applications for future restoration: `pm2 save`
5.  Kill the application process: `pm2 kill`
6.  Restore saved application processes: `pm2 resurrect`
7.  Verify the process is now running using: `pm2 list`
