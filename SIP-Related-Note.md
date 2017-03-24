## Performing Protected Actions During Upgrade
A distribution payload-free package can run inside the OS X installation environment while the install/upgrade occurs as described in the [readme](https://github.com/munki/createOSXinstallPkg#additional-packages). One function this allows is using `csrutil` to configure "safe" Netboot Server IPs if computers are regularly re-imaged across subnets. 

More information on the necessity of this setting and further background can be found [here](https://derflounder.wordpress.com/2015/09/05/netbooting-and-system-integrity-protection/).