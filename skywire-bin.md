## skywire-bin

[skywire-bin AUR](https://aur.archlinux.org/packages/skywire-bin)

Git clone:
```
https://aur.archlinux.org/skywire-bin.git
```

View [PKGBUILD](https://github.com/skycoin/AUR/blob/main/skywire-bin/PKGBUILD)<br>
View [cc.deb.PKGBUILD](https://github.com/skycoin/AUR/blob/main/skywire-bin/cc.deb.PKGBUILD)

#### Binaries provided

* skywire-visor
* skywire-cli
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

* skywire-autoconfig.sh
    - produces or updates a skywire configuration
    - determines the correct systemd service to enable and start by the presence of the config file
    - can take public key as argument to create a visor configuration using that public key as hypervisor
* skywire-autoconfig.service
    - enabled by skymanager.service
    - systemd service to produce skywire (hypervisor) config & start skywire on boot
* skywire-autoconfig-remote.sh
    - queries any node running at the .2 ip address of the current subnet for its public key
    - calls `skywire-autoconfig <pk>` to set the remote hypervisor to that public key
    - disables skywire-autoconfig-remote.service
* skywire-autoconfig-remote.service
    - enabled by skymanager.service
    - runs after the initial reboot to set up remote hypervisor
* skywire.service
    - `skywire -c /opt/sykywire/skywire.json`
* skywire-visor.service
    - `skywire -c /opt/skywire/skywire-visor.json`


#### `skywire-autoconfig`

the skywire-autoconfig is triggered to run by the post-install for all packages

![apt install skywire-bin](https://fiber.magnetosphere.net/img/apt_install_skywire-bin-0.6.0.png)

##### `skywire-autoconfig <public-key>`

![configure a remote hypervisor](https://fiber.magnetosphere.net/img/remote_hypervisor-0.6.0.png) 


