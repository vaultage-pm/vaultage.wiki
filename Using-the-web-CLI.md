## Guide overview

This guide shows you how to use the default UI that comes with Vaultage. Feel free to skip to the [Advanced](#advanced) section if you are already comfortable with the basics.

**Duration**: 5 minutes  
**Difficulty**: [easy](https://github.com/lbarman/vaultage/wiki#difficulty-levels)

## Outline

- [Getting started](#getting-started)
- [Practical tips](#tips)
- [Advanced usage](#advanced)
  - [Changing the master password](#changing-the-master-password)
  - [Setting a session timeout](#setting-a-session-timeout)
- [Configuration settings](#configuration-settings)

## Getting started

We assume you have a working deployment of Vaultage. Open a browser tab to the URL where you deployed Vaultage so you can follow along.

### Creating a vault

You need to create a vault the first time you access your installation. To do so, log-in using the `auth` command. Chose a username and password and **make sure to remember them**. You cannot decrypt your vault if you forget your password!  
Then, use the `gen` command to insert an entry in your Vault and complete the creation process.

![First time authentication and creation of an entry with the gen command.](/lbarman/vaultage/blob/master/resources/create_vault.gif?raw=true)

### Logging-in / Checking your credentials

It is a good idea at that point to check your credentials. Use the `auth` command again to sign-in again and ensure that you remember your credentials.

![Logging in](/lbarman/vaultage/blob/master/resources/auth.gif?raw=true)

If you do not remember your credentials, you need to restart from scratch: remove Vaultage's data files located by default in `~/.vaultage`. Note that if you do so, you will lose any information previously saved!
 
### Adding more entries

Now that everything is working properly you can start adding more entries to your vault. If you come from LastPass you can import all your passwords at once by following [this guide](/lbarman/vaultage/wiki/How-to-migrate-from-LastPass). Otherwise add entries manually with the `add` command.

![Manually adding an entry](/lbarman/vaultage/blob/master/resources/add_entry.gif?raw=true)

### Retrieving entries

Search for an entry using the `get` command followed by a keyword.  
If you simply want to list all entries use `ls`.

![Reading entries with get and ls](/lbarman/vaultage/blob/master/resources/get_ls.gif?raw=true)

### Editing an entry

Edit an entry with `edit <entry-id>` where _entry-id_ is the id of the entry you want to edit.

![Editing an entry](/lbarman/vaultage/blob/master/resources/edit.gif?raw=true)

### Removing an entry

Remove an entry with `rm <entry-id>` where _entry-id_ is the id of the entry you want gone.

![Removing an entry](/lbarman/vaultage/blob/master/resources/rm.gif?raw=true)

## Tips

With proper technique, you will find that a command line interface is much faster to use than a regular graphical interface. Here are some tips you can use to enhance your experience:

### Keep a tab open

Use your browser's `pin tab` feature to always keep Vaultage at hand. To do so, open Vaultage in a new tab, then right click on the tab and chose _Pin tab_.  
This way you'll be able to quickly access Vaultage whenever you need to fetch a password.

### Use the `help` menu

If you want to do something but don't know how, type `help` to display a list of available commands. Chances are you will find exactly what you need. If not, take a look at other pages in this wiki.  
If you still cannot figure it out, open an issue on this github repository and someone will get back to you shortly.

### Abuse the [Tab] key

Pressing [tab] :arrows_counterclockwise: on your keyboard tells the program to try and autocomplete what you are typing. If it cannot guess your exact intent, it will show a list of possible values you can enter.

## Advanced

### Changing the master password

It can be a good idea to change your master password once in a while. This way if bad guys have access to your old master password, they won't be able to open your vault.  
Use the `pwd` command to do so. **You should [do a backup](https://github.com/lbarman/vaultage/wiki/Local-setup-on-your-computer#backups--restore-important) before proceeding! If you mistype or forget the new password, then there is no going back!**.

![Changing the master password](/lbarman/vaultage/blob/master/resources/change_pwd.gif?raw=true)

### Setting a session timeout

You may be worried about keeping a tab open with all your secrets accessible. Fear not for you can set a timeout after which the tab clears all information and logs yourself out automatically. This way you can ensure that if you mistakenly leave your computer unattended and unlocked your computer won't just show anyone all of your secrets!

Use the `session_timeout` config setting:
```
config set session_timeout 100s
```

## Configuration settings

The web cli allows you to save some local configuration settings for your convenience. The config is stored in your browser and anyone with access to your browser can read and write your configuration.

Access configuration with the `config` command. Available settings are listed below:

#### `username_default` : Default auth username

If you do not want to type your username each time you authenticate, you can set this value and the username field will be pre-filled.

![default_username config](/lbarman/vaultage/blob/master/resources/config_username.gif?raw=true)

#### `hostname_default` : Default auth host

Sets the default host to connect to. The default host is the one used when the `auth` command is invoked without arguments. If this value is not set, then the address from which the webui was loaded is used instead.

![default_hostname config](/lbarman/vaultage/blob/master/resources/config_hostname.gif?raw=true)

#### `session_timeout` : Session timeout duration

Sets the time in seconds (s), minutes (m) or hours (h) after which your Vaultage session expires. Setting a value of 0 or clearing this config causes the session to never expire. It is a good idea to set this value to one or two minutes.

examples:
```sh
config set session_timeout 2m   # sets the timeout duration to two minutes
config set session_timeout 120s # same as above

config clear session_timeout # Disables session timeout
config set session_timeout 0 # Also disables session timeout
```