1. Attivare il repository "contrib". Nel file `/etc/apt/sources.list` devono essere presenti le seguenti linee di codice:
```
deb http://ftp.it.debian.org/debian/ wheezy main contrib
deb-src http://ftp.it.debian.org/debian/ wheezy main

deb http://security.debian.org/ wheezy/updates main contrib
deb-src http://security.debian.org/ wheezy/updates main
```
Una volta attivato il repository, aggiornare la lista dei pacchetti:
```
# apt-get update
```
2. Per installare il plugin:
```
# apt-get install flashplugin-nonfree
```