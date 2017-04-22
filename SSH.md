SSH est un protocol de communication sécurisé, nous l'utilisons pour nous connecter aux terminaux des VPS.

Nous avons choisi de désactiver la connexion directement sur le compte `root` ainsi que de désactiver la connexion par mot de passe. Les utilisateurs sont donc obligés de se connecter sur leur propre compte au moyen d'une clef privée.

## Configuration

Changements apportés au fichier `/etc/ssh/sshd_config`

    PermitRootLogin: no
    PasswordAuthentification: no

Ne pas oublier de recharger la configuration au moyen de `systemctl reload sshd`

## Problèmes rencontrés

1) Perte des clef d'accès

2) Oublie de la passphrase

3) Oublie du nom d'utilisateur

4) Oublie du mot de passe

5) Faut pas abuser, ya pas de n°5, on est déjà assez pas doué comme ça xD

## Clef

Les clef sont à ajouter dans le répertoire `/home/<user>/.ssh/authorized_keys` où `<user>` est le nom de l'utilisateur

Julien `julien`

    ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEAiL88Ja7Gwj1Gkg03MG4EdhXm4Bhnl6RrATkr85sJAspznaqZk3z66xe1PlC56Mf8q+fNtoyUc2ZPiEBY9Ls7mwi/T0vbBp0fOp2xPQfs/ZjomQ3XJCHD/ih39kMAQO/VtxbCrbjUWDFZvJQI2QqZ6odwp+GBQTLJzHXvi4zS68AtV0SnkW4gMulgAp23whETBdOmP06MiAzzAN8m8Y89N0QMRzgQDRRq+frtFWeT9GCIsEPwb/VtDyAF+G0BRfuULQRA/o7NTu2eXuCidZwlrJ0scweSvh31eIkk3oTFx02VP06pEZ/fcD6PEBDfpazuNA3E2uWMvb2kRL3Crj12TQ== Julien-PC-Fixe
    ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDF5xva/Ete64l+fYab+lyo0tV/3iuAMdXAKjLsILOl9fPXsAJpSGbF8AafEKiZk9wHf6aq+xRwYEL39XGviusX/qx35KyZQ/6tl0M6/azrbvRUzDsMw6x3UcPIl435fssI0Guvfh2uVkcb6P/LRXrXKixlMCZZxK5JhsXNe5Wh3L1c7AN9nWJJj+zbwdk6Dew5XDoj2Fa8DzloepacekdMzvtsWf2lPCfGE/FqKVdHArd4FTCblpm0LBOeIv0T4ZAn8jOsf8f6o1lAwzWyjOaHuJNiwaRtnYBXL3vKn6ebttZ7FdL18Sb0JyGoTtgFoONFaJUBaX3mpb+2ZNBMZ+Eb julien@Julien-Lenovo
    ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEAlebTNU64Ce4YKUFmKezNhFk17HqhJLQsT4ixwMx2Ita3zguQLwdssUHhC9CaloH8oxo1zTJI3cEJRk4J7OshhFvJfUmUH499tTcg9xc1RHUBygaCBnqUkDn2OBA8aZsDpcsqIwRIRZHhKM8LDNJXklZic1iVq5oM72kj7fjHQolq+DgUbVT+On6mmAaHsDV4RSPcspNtXcGlRet+bx4QjuB0Y4ZTsiKA4mvFJ7X0zmj+bDvgqkr/dsKa1887dztij2ARbEIkjqLqqRf40t+IR7zNqMFQc/vOs8yI3EWtyHFsvb/4T/NfguieyQkUbSsYrdeybqsNBohc3RAvYGbg/w== usb
    ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEAr0TR5OIqHmSDdoIXrJdgT6QyuQboHROKWlpS/Yr7m+NL+9wh3XSI9vi6Ul7nmPws2EzdUx3WrDVzpw7PTG04PgBO+BTcySXu2OMjiaZYOkbUPFbcX3rWj1vkyOCF9bVrebmPDk143eYQyRg3gQd8JsMimsi+vozadnrHnybNJTqK30Ak2Vi7COl/0hYctpTkKT504z9sIkkBY8RIUXeuCLb9MbUIjvwYVqFuvXVpArXHEVxbayFtHL2kHLgiy5bOYlmSFvGpkUjBf/cEFL+WI/yQ6jWn2kquPr+Kf5idzyx0oHhxEmFbz4HSktl600bHazmldvHo0tehekI/1OF96Q== ephec

Martin `martin`

    ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEA4chk5QIoivrDGH1vXHK06EO+pIGhv8WEbG6umTNcKeTd97OF20rcuwNIalDTtWXLBugn7nahEZszqmOas8c6iVCi1ithm95aZ3oTFfzGP/I9XB6cfucEZ6ZrqG13aA4srjtNgtggaicNyJGRdpFwHXikiyIIC9vT0Ql035RGmSDjhl8WMsDTvzbTmfIIncKra/5/YOuXubxBHrpxZrUiKfKsKSRpyOxiQT+7aPo79hWahwZngiOtECpKdQH94/Q1I0bPkxLuUDBS8H2ti8W4OdlsVV/fzC7LNFm27hnIdydHnov4skJIgvgrPpqs0yp6TeSbv6uYydla8QVniq1Q8Q== rsa-key-20170222

Pierre `pierre`

    ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEAs3nd+k9Vsn3hDEZq0OPwj1vQ0VwiZqjHXpufpY+OHd7VEMnQ4EROjmKMDxU9QbCEBfaifB+QT/8pSve5RJE9+8feMmEEyTqcyQArMrWg7LTtw6kNUdmzZXzjCv9D3WX1Hl5lv9a0+kBqE6FV59wqIV9wkGXO7JooZoy3K6dv3ktK7v4lqefYyCdMho90DAaor3vTCuU/0H9w3uZqv2ipHZ08gyvGUOLeQTa1+9bOynUPq/F2nc+AP3WL/a3UWd0TZhR3ni6oSx7Crl1liLJj0+svJSsPGGNMAiiV1EftU0Bzl6+u+SUUFmEyCS1+ezsvxZcao/hunPWHyLPwBjDM5w== rsa-key-20170315

Mme Vandenschriek `vvanden`

    ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQC9LUhn7RGvvRI1NG01VCy5hLkUAW1PjH/mfg6BsBjjPV63OuiJoBk5goqirAWUV5CaBjS7SatFsbJ36Y6QJJHB1//7GJ1Lry041rlvFzkdxrIYmSvWbor76jlYlSo0o7J9krkAjYfC42/rRV+TaV0qoaBpHmCARMa8Tl2Tc+ChFiN29vFYV9ld9ur/VVDune/4rCa3tw+FJhMAIUJgSAr2czl/1UHWavnmnMmXR3rFjof vvandens@ep643.ephec.be
