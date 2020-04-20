To set up the project for local development, do the following:
* [Create SSH Key](https://help.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) for your personal GitHub account (use your personal GitHub email).
* Follow all the steps to add the key. When you go to update your `~/.ssh/config` file to include the following:
```
Host github.com
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/personal_id_rsa
```
* Add the new SSH Key to your GitHub account.
* Clone the repository using the SSH remote endpoint.