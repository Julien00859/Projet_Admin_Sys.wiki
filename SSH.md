Nous avons choisi de désactiver la connexion directement sur le compte `root` ainsi que de désactiver la connexion par mot de passe. Les utilisateurs sont donc obligés de se connecter sur leur propre compte au moyen d'une clef privée.

Changements apportés au fichier `/etc/ssh/sshd_config`

    PermitRootLogin: no
    PasswordAuthentification: no

Ne pas oublier de recharger la configuration au moyen de `systemctl reload sshd`

Pour les flemmards, un script kifétou

    sudo sed "s/PermitRootLogin: yes/PermitRootLogin: no/" /etc/ssh/sshd_config > /etc/ssh/sshd_config
    sudo sed "s/PasswordAuthentification: yes/PasswordAuthentification: no/" /etc/ssh/sshd_config > /etc/ssh/sshd_config
    sudo systemctl reload sshd
