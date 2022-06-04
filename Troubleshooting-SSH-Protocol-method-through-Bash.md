There might be a few ways to troubleshoot SSH Protocol method through Bash:

- Check if your agent has the key, and the local program is able to access the remote program using the key.
   
    Execute the command `ssh -vT git@github.com` to get the output of the keys and accessibility issues (if any).

    If the key is not added successfully, it will show the output below (After a long output of trying all the currently saved keys):

    ![git-ssh-key-not-added](https://user-images.githubusercontent.com/38837385/172000384-27fad7c8-292f-4691-af5d-de0a54c743dc.png)

    If the key is successfully added with the help of previous steps, you'll see something like this (After a long output of trying all the currently saved keys):

    ![github-success-key-register](https://user-images.githubusercontent.com/38837385/172000527-7a157d4d-ff71-41a9-9f85-0170426c065b.png)

- If you're having trouble pulling the contents from your remote repository, then try adding the key to your agent (might be because the current bash session timed out, or maybe the program is asking for passphrase every time you're trying a pull/push/commit, etc. This will ask only once for passphrase.

    `$ ssh-add -K C:/your/path/to/ssh/key/.ssh/your-private-key-file-name`

