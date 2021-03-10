[Generating a new SSH](https://docs.github.com/en/github-ae@latest/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

Install openssh
```sh
yay -S openssh xclip
```

Create a new ssh key
```sh
ssh-keygen -t ed25519 -C "joaopedroaats@pm.me"
```

Start the ssh-agent in the background.
```sh
eval "$(ssh-agent -s)"
```

Add your SSH private key to the ssh-agent. If you created your key with a different name, or if you are adding an existing key that has a different name, replace id_ed25519 in the command with the name of your private key file.
```sh
ssh-add ~/.ssh/id_ed25519
```

Copies the contents of the id_ed25519.pub file to your clipboard
```sh
xclip -selection clipboard < ~/.ssh/id_ed25519.pub
```

