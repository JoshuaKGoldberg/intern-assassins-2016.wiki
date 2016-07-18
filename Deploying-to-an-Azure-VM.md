These steps were done on a Windows Server 2012 VM in Azure.

## Prerequisite Installs
Follow the steps in README.md for setting up MongoDB and friends.
Install:
* Google Chrome
* Visual Studio Code
* Git for Windows
* Node 6.X
* MongoDB

## Site Runtime
These steps are a superset of what's in README.md.
* In one CMD window, run `mongod` to start MongoDB.
* In another:
  * `git clone` `https://github.com/joshuakgoldberg/intern-assassins` under a short directory path, such as `C:/Code`.
  * `npm install && npm install -g gulp`
  * `gulp` to build
  * Copy `assassins.default.json` to `assassins.json`. Get production-ready contents of that file from @jogol.
  * `node src\main` to run

## IIS
Under Server Manager, go to Manage > Add Roles and Features, and add the Web Server (IIS) features.

## Ports
Windows Firewall will block incoming connections on the ports this uses, specified in `assassins.json`.
* Go to Windows Firewall > Advanced settings (left column)
* Under Inbound Rules (left column), click New Rule... (right column).
* Make a Port rule for the range of RCP ports expected to be used. We use 3000-4000 as an example.

## DNS
You should now be able to access the VM via HTTP at some URL like `http://40.83.186.45:3000/`, where `40.83.186.45` is the IP and `3000` is the HTTP port specified in `assassins.json`.

*More to be filled out by KK!*