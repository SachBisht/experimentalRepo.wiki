# Prerequisites
* Git installed
* TortoiseGit installed
* puTTY Key Generator.
* A Remote Repository
* Access to that repository

# Steps

Follow the steps below to know how to access remote repository through SSH protocol, using TortoiseGit.

1. Search your windows for PUTTYgen program, and run the program.
2. Select ECDSA encryption method for your key. (This is because some new versions of TortoiseGit might not support RSA or DSA encryptions. You can try with different methods and see which one is supported by your version of TortoiseGit).

![putty-enc-ecdsa](https://user-images.githubusercontent.com/38837385/172012499-6d48ea4e-ca8b-4845-9b52-948be6bb5f77.png)

3. Now, click on `Generate` button. It will ask you to move your mouse for random values generation for the key.

It will show a screen something like this, once its done:

![putty-enc-ecdsa-key](https://user-images.githubusercontent.com/38837385/172013027-51d71d74-8d4c-4238-ba24-92579bf7ffd3.png)

5. Save the public as well as private keys (without passphrase, if the place you're saving it at, is not accessible by someone else)
6. Once saved, open your remote VC program (Github, here), and go to its settings section, and add this newly created public key to the key section, with a new name.

![github-ssh-key-add](https://user-images.githubusercontent.com/38837385/172013333-f3b6c7bd-a64e-49f4-8e49-00a7ceb34e85.png)

7. Now, open TortoiseGit settings from the context menu when you right click on/ inside the repository directory (or when cloning, its almost same process, but you'll have to click on `Manage`, and it will take you to the options shown at `Step 8`.
8. You will see a window similar to the one shown below:

![tortoisegit-settings](https://user-images.githubusercontent.com/38837385/172013498-3708294f-d807-4c57-bff0-9036d5a94fa8.png)

9. Select `Git -> Remote : origin`, and add the path to Putty Key, that was generated and saved in `Step 5`. Press `Apply` and `Save`.

![tortoisegit-settings-add-puttykey](https://user-images.githubusercontent.com/38837385/172013681-21309330-1aa7-4a26-82b0-634bc8b235b6.png)

10. Once done, just verify if your current SSH client is `TortoiseGitPlink.exe` or not. If not, update it to `TortoiseGitPlink.exe`.

![tortoisegit-settings-sshClient](https://user-images.githubusercontent.com/38837385/172013748-e73a20c4-7490-4825-af83-668ef09b2e09.png)

11. Save, and then try to take a pull for the repository. It should be a success.

![tortoisegit-settings-sshClient](https://user-images.githubusercontent.com/38837385/172013878-ee0f4e35-8191-4d6f-ab37-eeecfb0c3feb.png)

**The Remote repository accessing through SSH Protocol, using TortoiseGit was a success. Hope you've been able to do the same. If not, check if there is any kind of troubleshooting at the [[troubleshoot page| https://github.com/SachBisht/experimentalRepo/wiki/Working-with-Remote-repos-from-your-local-machine#troubleshooting]].**