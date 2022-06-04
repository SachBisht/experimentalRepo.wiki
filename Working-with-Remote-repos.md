# Prerequisite

* PC/Laptop
* Windows on the device above. 
* Git installed on the OS above. 
* TortoiseGit installed on the OS above.
* Enthusiasm installed on your mind.
* A Saturday Evening.
* Coffee (not optional).


# Introduction
 Git has several ways of accessing your remote repository from your local machine.
 They are:
 * Zip Method - Used when a repository clone is required for read-only purposes.
 * SSH Method - This method is used when you're using the SSH Protocol as the authentication medium.

    There are two basic ways of using SSH Protocol:
    * [[The Bash way| SSH Protocol Through Bash]]
    * [[The TortoiseGit way| SSH Protocol Through TortoiseGit]]

 * HTTP Method - This method is used whey you're using your credentials as a way to access the remote repository. This is the recommended method to be used, if you're using TortoiseGit as a medium to remotely access your repo. It will ask your credentials for the first time and save them for whenever required in a handshake.

    Check this [article](https://medium.com/@zoegroes/easy-quick-setting-up-tortoisegit-credential-bccc8baf802f) to find out how credentials are added in TortoiseGit.

# **Troubleshooting**

**Issues with SSH Accessibility - Git Bash**

- Check if your agent has the key, and the local program is able to access the remote program using the key.
   
Execute the command `ssh -vT git@github.com` to get the output of the keys and accessibility issues (if any).

If the key is not added successfully, it will show the output below (After a long output of trying all the currently saved keys):

![git-ssh-key-not-added](https://user-images.githubusercontent.com/38837385/172000384-27fad7c8-292f-4691-af5d-de0a54c743dc.png)

If the key is successfully added with the help of previous steps, you'll see something like this (After a long output of trying all the currently saved keys):

![github-success-key-register](https://user-images.githubusercontent.com/38837385/172000527-7a157d4d-ff71-41a9-9f85-0170426c065b.png)

- If you're having trouble pulling the contents from your remote repository, then try adding the key to your agent (might be because the current bash session timed out, or maybe the program is asking for passphrase every time you're trying a pull/push/commit, etc. This will ask only once for passphrase.

    `$ ssh-add -K C:/your/path/to/ssh/key/.ssh/your-private-key-file-name`

