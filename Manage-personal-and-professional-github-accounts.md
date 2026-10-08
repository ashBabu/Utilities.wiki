### Generate SSH keys for each accounts [here](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#generating-a-new-ssh-key)
* `ssh-keygen -t ed25519 -C ash.babu@headlight.ai`  
* Enter a file in which to save the key: `/home/YOU/.ssh/id_ed25519_hai` and ENTER
* Optionally give passwords twice on prompt

### Adding your SSH key to the ssh-agent
* `eval "$(ssh-agent -s)"`
* `ssh-add ~/.ssh/id_ed25519_hai`

### [Adding a new SSH key to your github account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account#adding-a-new-ssh-key-to-your-account)
* `cat ~/.ssh/id_ed25519_hai.pub`
* Copy the contents
* `Github --> Settings --> SSH & GPG Keys --> New SSH Key`

### Making `.gitconfigs`
* Create appropriate folders. For example `mkdir -p ~/Ash/repo/personal ~/Ash/repo/headlight`
* `nano ~/.gitconfig`
```
[user]
    name = ashbabu
    email = shyamashi@gmail.com

[includeIf "gitdir:~/Ash/repo/headlight/"]
    path = ~/.gitconfig-headlight

[includeIf "gitdir:~/Ash/repo/personal/"]
    path = ~/.gitconfig-personal
```
* `nano ~/.gitconfig-headlight`
```
[user]
    email = ash.babu@headlight.ai
[core]
    sshCommand = ssh -i ~/.ssh/id_ed25519_hai -o IdentitiesOnly=yes
```
* `nano ~/.gitconfig-personal`
```
[user]
    email = shyamashi@gmail.com
[core]
    sshCommand = ssh -i ~/.ssh/id_ed25519_personal -o IdentitiesOnly=yes
```
