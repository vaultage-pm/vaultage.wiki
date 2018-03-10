## Guide overview

This guide shows you how to use the default UI that comes with Vaultage. Feel free to skip to the Advanced [TODO: link] section if you are already comfortable with the basics.

**Duration**: 5 minutes  
**Difficulty**: [easy](https://github.com/lbarman/vaultage/wiki#difficulty-levels)

## Getting started

We assume you have a working deployment of Vaultage. Open a browser tab to the URL where you deployed Vaultage so you can follow along.

### Creating a vault

You need to create a vault the first time you access your installation. To do so, log-in using the `auth` command. Chose a username and password and **make sure to remember them**. You cannot decrypt your vault if you forget your password!  
Then, use the `gen` command to insert an entry in your Vault and complete the creation process.

![First time authentication and creation of an entry with the gen command.](/lbarman/vaultage/blob/19e4b234dc2bd833cb3dd8ca1e612b416f4edbdc/resources/create_vault.gif?raw=true)

### Logging-in / Checking your credentials

It is a good idea at that point to check your credentials. Use the `auth` command again to sign-in again and ensure that you remember your credentials.

![Logging in](/lbarman/vaultage/blob/c262a9f1fa5eebfa00d65fda11f355fdcf06aa27/resources/auth.gif?raw=true)
 
### Adding more entries

[TODO: what to do if the user can't log in anymore ? => Remove ~/.vaultage]

Now that everything is working properly you can start adding more entries to your vault. If you come from LastPass you can import all your passwords at once by following [this guide](/lbarman/vaultage/wiki/How-to-migrate-from-LastPass). Otherwise add entries manually with the `add` command.

![Manually adding an entry](/lbarman/vaultage/blob/c262a9f1fa5eebfa00d65fda11f355fdcf06aa27/resources/add_entry.gif?raw=true)

### Retrieving entries

Search for an entry using the `get` command followed by a keyword.  
If you simply want to list all entries use `ls`.

![Reading entries with get and ls](/lbarman/vaultage/blob/c262a9f1fa5eebfa00d65fda11f355fdcf06aa27/resources/get_ls.gif?raw=true)


TODO:
- edit an entry
- remove an entry

## Tips
Use [Tab] all the time

## Advanced
- Change master password
- Config
