### Skycoin in the AUR


The [Archlinux User Repositories](https://aur.archlinux.org/) (AUR) is a community-driven repository for Arch users. It contains package descriptions (PKGBUILDs) that allow you to compile a package from source with makepkg and then install it via pacman on archlinux-based systems.

The [skycoin/AUR](https://github.com/skycoin/AUR) repository allows these AUR packages to be maintained from a single github repository.

The AUR repositories now include additional builds for debian packages. An additional deb.PKGBUILD or cc.deb.PKGBUILD is included for this functionality.

#### Currently maintained packages

Without the `-bin` suffix, the package is built from the latest versioned release archive.

If no release archive is available, cloned git sources are used.

##### CX

* [cx]()
* [cx-bin]()
* [cx-chains]()
* [cx-game]()
* [cxo]()

##### Skycoin

* [skycoin]()
* [skycoin-bin]()
* [skycoin-explorer]()
* [skycoin-hardware-wallet-daemon]()
* [skycoin-hardware-wallet-go]()


##### Skywire

* [skywire]()
* [skywire-bin](../skywire-bin)
* [skywire-dmsg]()
* [skycoin-font]()
