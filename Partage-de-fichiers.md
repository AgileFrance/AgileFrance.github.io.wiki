L'association utilise [Keybase](https://keybase.io/) notamment pour le partage de fichiers entre membres du bureau.

# Installation

- [Installer Keybase](https://keybase.io/download)
- Rejoindre l'équipe. Dans le menu Teams, cliquer sur _Join a team_ et indiquer `agile_france`.

# Récupérer des anciennes de versions de fichiers

Si vous avez par mégarde modifié ou supprimé des fichiers, le système de fichiers utilisé par Keybase permet de récupérer une version antérieure (jusqu'à 2 semaines)

Pour voir l'état d'un répertoire il y a 30 minutes :

`keybase fs ls --reltime 30m /keybase/team/agile_france`

Pour copier la version d'un fichier il y a 30 minutes vers un sous-répertoire actuel de keybase :

`keybase fs cp --reltime 30m /keybase/team/agile_france/Bilans/mon_fichier /keybase/team/agile_france/`

Pour copier la version d'un répertoire supprimé il y a 30 minutes vers un sous-répertoire actuel de keybase :

`keybase fs cp --reltime 30m -r /keybase/team/agile_france/Bilans/2020 /keybase/team/agile_france/`


Plus d'infos disponible dans la [documentation keybase](https://book.keybase.io/docs/files/details#time-travel)


