Use this dev guide to help you get started with working on **gopher-wood**.

## Setup

You will need node and npm installed. Once these have been installed, simply clone the repository and run `npm install` to get started. As always, look into `package.json` to see what scripts are available.

## Hosting

**gopher-wood** is hosted on Hostinger. Make sure you get the credentials from vcheeze so you can access the account. We have set up an Ubuntu 20.04 server, using pm2 and Nginx to serve the web app.


We utilize [Hostinger](https://www.hostinger.com)'s VPS plan to host the app. The domain is currently bought from [GoDaddy](https://www.godaddy.com). The server that we have chosen in Hostinger is an Ubuntu 20.04 server. [Digital Ocean](https://www.digitalocean.com) has a lot of neat tutorials for Ubuntu, and for different versions as well, so it's definitely worth checking out what they have.

We have set up an admin user to access the VPS server - this is so that we are not always accessing the server with the root user, who has total control over the server and can accidentally perform destructive tasks that can take a lot of time and effort to repair. If you don't have the credentials for the admin user, either ask vcheeze, or you just shouldn't have it in the first place.

On the server, vcheeze has installed all the necessary tools such as `node`, `npm`, `git`, `pm2`, `nginx`, `mariadb`, etc. Detailed steps can be seen on some documentation somewhere (Medium.com or somewhere else). Essentially, `pm2` is used to run the app, and `nginx` is used as a proxy to connect our domain to the server. Of course, for the domain to be mapped to the server, we also need to point the DNS record on GoDaddy to our server's IP address.

In order to deploy the app, simply `cd` into the app directory, do a `git pull`, `npm i` if `package.json` has been changed, then `npm run build`. pm2 should pick up the changes automatically from `__sapper__/build/` and serve the updated files. If your changes are not reflected, simply run `pm2 restart [PID of our process]` in the terminal. You can find the PID by entering `pm2 list`. If you need to start an entire new process, run `pm2 start __sapper__/build` to start serving the app. There should also be a service configured called `pm2-gw-admin` that automatically starts serving our app when the system starts up again (i.e. after a reboot).

MariaDB on the server is used to store IVC appointments, as well as the current queue number.