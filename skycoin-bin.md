## skycoin-bin

Binary release of the skycoin wallet

[skycoin-bin AUR](https://aur.archlinux.org/packages/skycoin-bin)

Git clone:
```
https://aur.archlinux.org/skycoin-bin.git
```

View [PKGBUILD](https://github.com/skycoin/AUR/blob/main/skycoin-bin/PKGBUILD)<br>
View [cc.deb.PKGBUILD](https://github.com/skycoin/AUR/blob/main/skycoin-bin/cc.deb.PKGBUILD)

#### Binaries provided

* skycoin
* skycoin-cli


#### Installation path
```
/opt/skycoin
```

#### Gui dir
```
/opt/skycoin/src/gui/static/
```

#### Script and systemd service reference
[script and systemd service archive](https://github.com/skycoin/AUR/blob/main/skycoin-bin/skycoin-scripts.tar.gz?raw=true)

* skycoin-wallet.sh
   launches the skycoin wallet with the typical default values

```
skycoin -gui-dir=/opt/skycoin/src/gui/static/ -launch-browser=true -enable-all-api-sets=true -enable-gui=true -log-level=debug
```