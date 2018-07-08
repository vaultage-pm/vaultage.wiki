## Overview

Vaultage is meant to be installed on a private server. This guide shows one way to install Vaultage on such server, with SSL encryption and backups. We will assume you have SSH access to a debian distribution (Ubuntu works as well).

**Duration**: 30 minutes  
**Difficulty**: [medium](https://github.com/vaultage-pm/vaultage/wiki#difficulty-levels)

## Prerequisites

You need ssh access to a linux server. The server should be reachable with http and https as well.

## Vaultage

The first step consists in installing Vaultage itself. We will use Docker to install Vaultage as this will make later maintainance easier.

### Installing Docker

Some hosting provider now offer to create virtual servers with Docker pre-installed. If that is not your case, then you will have to install Docker as explained [here](https://docs.docker.com/install/linux/docker-ce/debian/#set-up-the-repository).

If you do not want to use Docker, you can install Vaultage using NodeJS as explained in [this guide](https://github.com/vaultage-pm/vaultage/wiki/Local-setup-on-your-computer). However the instructions we provide in the present guide are specific to a Docker based setup.

### Installing Vaultage

We will create a folder where vaultage can store its data and then start a docker container configured to use that folder.

First create the storage folder. For instance in /etc/vaultage.

```
sudo mkdir /etc/vaultage
sudo chown 1000:1000 /etc/vaultage
```

The second command grants the proper access rights to the folder such that Vaultage can write to it.

Now we start the container:

In this example, we run Vaultage on port `8080` and we use `/etc/vaultage` to store the configuration and encrypted vault.

```
sudo docker run -d --init --restart always --name vaultage -p 8080:3000 -v /etc/vaultage:/home/node/.vaultage hmil/vaultage
```

Verify that all is working well by connecting to http://address-of-your-server:8080. You should see the Vaultage interface. **Using the installation as-is is extremely unsafe! Please continue through the guide.**

## Reverse proxy

### Setup

A reverse proxy allows you to deploy multiple services on the different subdomains and encrypt connections with the outside world. It will also make firewall management easier and therefore make the whole setup safer.

First, install nginx:

```
sudo apt-get install nginx
```

You can check that it is working by navigating to http://address-of-your-server .

We want to get rid of the default page though so disable the default configuration like this:

```
sudo rm /etc/nginx/sites-enabled/default
```

### Configuration

Get the sample configuration file using wget:

```
wget https://raw.githubusercontent.com/vaultage-pm/vaultage/master/resources/sample-nginx-config
```

Now set your domain name in an environment variable called "VAULTAGE_DOMAIN". For instance if you want to host vaultage on `vaultage.mywebsite.perso`, then type:

```
export VAULTAGE_DOMAIN="vaultage.mywebsite.perso"
```

(Of course, you need to own this domain and it should point to your server already).

Now we will copy the configuration file to the nginx configuration folder and activate it:

```
DOLLAR=\$ sudo -E sh -c "envsubst < sample-nginx-config > /etc/nginx/sites-available/vaultage"
sudo ln -s ../sites-available/vaultage /etc/nginx/sites-enabled/vaultage
```

Create the follwing directory which we will use in the next section:
```
sudo mkdir -p "/var/www/letsencrypt/vaultage"
sudo chown www-data:www-data "/var/www/letsencrypt/vaultage"
```

And then reload nginx:
```
sudo service nginx reload
```

This will not do anything right now, but it will allow you to serve vaultage over HTTPS. Please keep reading.

## SSL certificate

To generate the SSL certificate, we will use [certbot](https://certbot.eff.org/). Install it according to the documentation then continue reading this guide.

### Install certbot

If you are on **Debian Jessie**, run:
```
sudo sh -c "echo 'deb http://ftp.debian.org/debian jessie-backports main' >> /etc/apt/sources.list"
sudo apt-get update
sudo apt-get install certbot -t jessie-backports
```

**Otherwise**, follow the instructions on [certbot's official website](https://certbot.eff.org/).

### Generate a certificate

Then generate your SSL certificate using the following command:

```
sudo certbot certonly --webroot -w /var/www/letsencrypt/vaultage -d $VAULTAGE_DOMAIN
```

Next, you need to **instruct nginx to use your newly created certificate**. Open _/etc/nginx/sites-available/vaultage_ and follow the instructions in the file. `sudo nano /etc/nginx/sites-available/vaultage`

**Once you have finished modifying the file**, reload nginx:

```
sudo service nginx reload
```

And navigate to your server using HTTP**S** ( http://address-of-your-server ).

Congratulations! You now have a basic setup of Vaultage. In the next sections, we will show you how to set up a firewall to enhance your security and then we give you an example of a backup mechanism so your passwords are secured somewhere.

## Backup

TODO

- Create a shell script which zips the contents of vaultage's data dir and sends it to some cloud backup (s3 for instance)
- Create a shell script which lists the available backups
- Create a shell script which retrieves the backup, unzips it and replaces Vaultage's storage dir with the new contents
- Provide instructions to configure a cron to launch the backup script periodically.