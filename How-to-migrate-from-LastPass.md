## Guide overview

This guide will show you how to migrate all your passwords from LastPass into Vaultage. If you haven't done so already, you should deploy Vaultage to your server.

**Duration**: 5 minutes  
**Difficulty**: [easy](https://github.com/vaultage-pm/vaultage/wiki#difficulty-levels)

## Step 1: Dump your passwords from LastPass

Go to [lastpass.com](https://lastpass.com/) and log into your account.

Once you are logged into your vault, go to "More Options" in the menu on the left then "Advanced" and then click on "Export".

[![LastPass menu entry to export passwords](/vaultage-pm/vaultage/blob/master/resources/lastpass_export.png?raw=true)](/vaultage-pm/vaultage/blob/master/resources/lastpass_export.png?raw=true)


You will be prompted your master password again and then you will be shown a list of all your passwords. Select **all the text** and paste it in a file.

**warning:** You need to copy and paste the text of the export page into a text document. The file you get from saving the page from your browser cannot be imported in Vaultage.


## Step 2: Upload your passwords to Vaultage

Log into your Vaultage instance using the `auth` command.

Type `import-csv` to import the passwords. Vaultage will open a file selection dialog. Chose the file you saved in step 1.  
Once you've selected the file, you will be asked a few questions to help Vaultage figure out how to import your passwords. The answers should be pre-filled in which case all you don't need to type anything, just validate each answer by pressing the Enter key.

![Screenshot of the csv-import in Vaultage](/vaultage-pm/vaultage/blob/master/resources/lastpass_csv_import.png?raw=true)

You're almost set, all you have to do now is verify the imported contents and clean up. Make sure to read the next step!

## Step 3: Verification & Cleanup

Use the `ls` command to verify the new contents of your Vault. If everything looks good you're all set. **Don't forget to remove the dump file from your computer!** You don't want bad guys to put their hands on it.

Well done, you've just migrated to Vaultage! :1st_place_medal:  
Sit back, relax and enjoy a worry-free web browsing experience.

Should you ever find something annoying in using Vaultage or if you think of a great feature to add, make sure to submit an issue so we can discuss it. Contributions are always welcome!


Found an error in this guide? Please open an issue to let us know :+1: 



