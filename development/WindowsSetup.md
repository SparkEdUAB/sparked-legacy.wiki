# Windows Development Environment Setup

This page outlines how to configure your Windows machine for SparkEd Development.

## Install Node.js

Download Node.js from [NodeJS Download](https://nodejs.org/en/download/) and run the executable. Be sure to add NodeJS to your PATH variable (this should be an option during the install process).

## Install Git  

1.  Download Git from [Git Download](https://git-scm.com/download/win) and run the installer. 

## Install Meteor
[More Info](https://www.meteor.com/install)

1.  Download the Windows Installer from [Meteor](https://www.meteor.com/install) and run the installer.

## Clone Repository

1.  Open Command Prompt, make sure you are in the root directory or the directory where you want to store the application.
2.  Create new directory: `mkdir SparkEd`
3.  Cd into the directory: `cd SparkEd`
4.  Clone the repository: `git clone <repository_git_link>`

## Build and Run application

1.  Cd into the application directory
2.  Install dependency packages: `npm install`
3.  Run application: `meteor run` 
4.  To verify that the application is running navigate to `http://localhost:3000` in your browser.