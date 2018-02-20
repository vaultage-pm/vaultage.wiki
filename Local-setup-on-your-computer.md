This guide explains how to set up Vaultage on your own computer for a local usage.

Note that Vaultage is mainly made to run on a private server such that it can be accessed by its users from anywhere. If you run it locally, you will not be able to access your passwords from another device.

**Duration**: 10 minutes  
**Difficulty**: [easy](https://github.com/lbarman/vaultage/wiki#difficulty-levels)


## Installing node.js

Vaultage runs on node.js, a JavaScript execution environment. If you haven't done so already, you should install node.js. We put our personal recommendations below to help you setup node on your OS.

### On Windows

Download and run the windows installer from [the download page on nodejs.org](https://nodejs.org/en/download/). Make sure to grab the one that says "LTS".

We recommend that you download the [git bash](https://git-scm.com/downloads) as well. Even though you will not need git, the shell it provides looks close enough to a unix shell so you will be able to follow the rest of this guide by the book.
In the remaining of this guide, when you see "open a terminal", think "open the git bash".

### On Linux
We recommend that you follow the procedure described here to install node.js and that you do not try to install it from debian's packet manager. Many have tried and many have failed.

The best way to install node.js at the moment is through [Node Version Manager (NVM)](https://github.com/creationix/nvm), a nifty utility which allows you to install and switch between different versions of node.js.

Please follow the [installation](https://github.com/creationix/nvm#installation) section of NVM's documentation and come back here when you are done. (spoiler: You only have to copy-paste one command in your terminal but it changes when they release new versions so I can't copy it here.)

Now that you have installed NVM, run the following command to download a version of node we support:
```
nvm install --lts
```

You can check that node.js was successffully installed by running:

```
node -v
```

This should show a version number. For instance `v8.9.4`.

### On Mac OS

Download the "LTS" version from the [official website](https://nodejs.org/en/download/) and install it.

## Installing Vaultage

You are now ready to install Vaultage. Open a terminal and run the following command:

```
npm install -g vaultage
```

That's it.

## Running Vaultage

To run Vaultage, simply type:

```
vaultage-server
```

It will show something like "Server is listening on port 3000".

If it shows an error like "Error: listen EADDRINUSE :::3000", then the server may already be running or something else may be using that port.
**TODO**: _add option to chose the port on which vaultage runs otherwise you're f-ed_


If it worked, open your web browser and navigate to [http://localhost:3000](http://localhost:3000). You're in! Go to the [TODO: usage guide] to find out how to use your next-gen password manager.

## Backups & Restore (**important!**)

Vaultage creates files in `~/.vaultage` (a folder named `.vaultage` inside your home folder, that is: `/Users/username/.vaultage` on MacOS, `C:\Users\username\.vaultage` on Windows and `/home/username/.vaultage` on linux). You should back up those files from time to time and save them to a secure storage like a USB stick or dropbox (**TODO: It's actually not a bad idea to use vaultage with dropbox. Heck why didn't we do a native CLI with a database file in a synced folder???**). If those files are lost, all your passwords are lost as well. However if bad guys find those files, they won't be able to steal your passwords unless they also know your master password (which should be a strong password). **TODO: @lbarman , @christophetd : How long would it take to crack the database file?**

To restore a Vaultage backup, simply do the opposite: Copy the saved files back into `~/.vaultage`, making sure you replace the files there or create the folder if it is not there yet.






