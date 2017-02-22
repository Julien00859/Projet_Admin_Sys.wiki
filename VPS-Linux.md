## On your own VPS

1. Create a account on each VPS for each person in the group
2. As root run the command `# useradd -m -s /bin/bash <username>` where `-m` will create a home directory at `/home/<username>`, `-s /bin/bash` will attach shell to the interface and `<username>` is the name of the user (dont type <>)
2. As root run the command `# passwd <username>` to protect the user with a password (the user can't connect throught ssh otherwise), the password should be `pommepoire` and later modified by the user himself
3. Ass root add each user in the sudo group: `# usermod -aG sudo <username>` where `-aG` stands for add group

## RSA Key generation

1. Click on `generate` and do some randomness by moving the move on the upper box
2. Save both private key as ppk (used by tools like putty and winscp) format and openssh format (used by bash under windows) on your computer
3. Copy the long text at the top of puttygen somewhere, it's an openssh public key and we'll use it later

## On each VPS

1. Connect to a VPS using your login name and the password `pommepoire`
2. When connected, change your password by typing `$ password`, you can type your very own password, no one else can know it
3. In your home directory, create the directory `.ssh`: `$ mkdir .ssh`
4. In that dir, create a file `authorized_keys` and put inside the openssh public key. `vim .ssh/authorized_keys`
5. Exit and try loging using your private key file

