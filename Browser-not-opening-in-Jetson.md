* `sudo snap download snapd --revision=24724`
* `sudo snap ack snapd_24724.assert`
* `sudo snap install snapd_24724.snap`
* `sudo snap refresh --hold snapd`
* `sudo apt-mark hold snapd`
* `sudo systemctl restart snapd.socket snapd.service`
* `sudo reboot now`
