# Installation
This guide will use [PM2](https://pm2.keymetrics.io/) to run the system. However,  you can use your process manager of choice if you desire so. We'll also use a debian server, but any other system should be fine as well.

## Installing dependencies
First, we'll install [Node.js](https://nodejs.org) using [NodeSource](https://github.com/nodesource/distributions). You can find the commands needed for doing so [here](https://github.com/nodesource/distributions/blob/master/README.md#installation-instructions). We're interested in Node 18 for Debian, so for this example, we used:
```cmd
curl -fsSL https://deb.nodesource.com/setup_18.x | bash - &&\
apt-get install -y nodejs
```
Now also install Git, as you'll need it to clone this repository.
```cmd
apt-get install -y git
```
## Cloning the repo
To clone the repo, simply run
```cmd
git clone https://github.com/JoLoZ/open-plan-shift.git
```
Afterwards, we also want to install all dependencies needed for the system, so run
```cmd
cd open-plan-shift
npm install
```
## Making it run forever
Having it installed is nice, but it keeping it up and running is better. We'll be using PM2 to keep an eye on our app and restart it if it dies.
To install PM2 globally, run
```cmd
npm install -g pm2
```
and then to start it, run
```cmd
pm2 start index.js --name OpenShiftPlan
```
This starts the system and make sure it never goes down. You should be able to reach it at `http://<your server IP>:80`. However, if our entire server reboots, it'll still be gone. To prevent this, run
```cmd
pm2 startup
```
and follow the instructions it displays to you in order to automatically launch it right as the server starts.

You might have noticed that you're stuck on a login screen when trying to access the server without a password. To obtain your password, run
```cmd
pm2 logs OpenShiftPlan
```
and look for a line that says `IMPORTANT!` at the beginning. It contains your unique super admin token. 
> 🚨 Treat it like a password and store it somewhere safely. The system is not able to show it to you again in the future!
# Setup
If you've followed the previous instructions and logged in, you'll be greeted with a 3 step setup. This is the place where you choose your language, site theme and name.

## Getting of the superadmin account
Afterwards, you'll be redirected to the home page. Once there, click the `Edit keys` button. It'll bring you to a table with a form below. Fill out the form like this:
Key                          | Name        | Permissions
-----------------------------|-------------|------------------
*a safe and secure password* | *your name* | `admin,self,view`
> ℹ️ You can find out about permissions on the [Permissions] page.