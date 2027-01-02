# 3- What is SSH Key? Create and use it

## What is SSH Key?
An SSH key is a pair of cryptographic keys used to authenticate
with a server such as GitHub without typing a password.
- Private key (id_ed25519): stays on my computer and is never shared.
- Public key (id_ed25519.pub): added to my GitHub account.

## Create the key
    ssh-keygen -t ed25519 -C "your_email@example.com"
    cat ~/.ssh/id_ed25519.pub

## Add it to GitHub
Settings > SSH and GPG keys > New SSH key > paste the public key.

## Test it
    ssh -T git@github.com

## Use it
    git clone git@github.com:USERNAME/REPO.git
    git push