## skywire-bin

[skywire-bin AUR](https://aur.archlinux.org/packages/skywire-bin)

#### AUR source repo
```
https://aur.archlinux.org/skywire-bin.git
```

#### Builds
[PKGBUILD](https://github.com/skycoin/AUR/blob/main/skywire-bin/PKGBUILD)<br>
[cc.deb.PKGBUILD](https://github.com/skycoin/AUR/blob/main/skywire-bin/cc.deb.PKGBUILD)

#### Binaries

* skywire-visor
* skywire-cli

#### App Binaries
* vpn-server
* vpn-client
* skysocks
* skysocks-client
* skychat

#### Installation path
```
/opt/skywire
```

#### Script and systemd service reference
[script & systemd service archive](https://github.com/skycoin/AUR/blob/main/skywire-bin/skywire-scripts.tar.gz?raw=true)

* skywire-autoconfig(.sh)
    - **triggered to run by the post-install and on upgrades for all packages**
    - geenerates or regenerates a skywire configuration
    - determines the correct systemd service to enable and start by the configuration of remote hyprevisors
    - can take public key as argument to create a visor configuration with remote hypervisor public key
    - can take "0" as argument to reset to the default hypervisor configuration
* skywire-autoconfig.service
    - enabled by skymanager.service (skybian)
    - systemd service to produce skywire (hypervisor) config & start skywire on boot **in the context of installing skywire in a chroot!**
* skywire.service
    - `ExecStart=/usr/bin/skywire -pk`
* skywire-visor.service
    - `ExecStart=/usr/bin/skywire -p`


#### `skywire-autoconfig` environmenntal variables

```
NOAUTOCONFIG=true
```
Exit the script immediately after invocaion

```
```

```
```

```
```

```
```

```
```

```
```

```
```

```
```

```
```

```
```

