https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent

`ssh-keygen -t ed25519 -C "your_email@example.com"`

``ssh-keygen -t ed25519 -C "joaopedroaats@pm.me"``

> Enter a file in which to save the key (/home/YOU/.ssh/id_ALGORITHM):[Press enter]

> Enter passphrase (empty for no passphrase): [Type a passphrase]

> Enter same passphrase again: [Type passphrase again]

`cat /home/joaopedro/.ssh/id_ed25519.pub`

https://github.com/settings/keys

`eval "$(ssh-agent -s)"`

`ssh-add ~/.ssh/id_ed25519`