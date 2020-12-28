## Features
- installs wiedehopf's detached readsb fork
- makes it possible to change gain without editing a file
- configure location easily
- automatically reconfigures fr24feed/rbfeeder (if installed)

## Installation

Paste or enter the following commands:

```
sudo bash -c "$(wget -q -O - https://raw.githubusercontent.com/wiedehopf/adsb-scripts/master/readsb-install.sh)"
```

## Web Interface

- available at http://address-of-pi/radar

Optionally add other interfaces:
- https://github.com/wiedehopf/dump1090-retro-html#installation
- https://github.com/wiedehopf/tar1090#tar1090

## Change gain with provided helper:

Command:
```
sudo readsb-gain 43.9
```

Available gain settings:
```
0.0 0.9 1.4 2.7 3.7 7.7 8.7 12.5 14.4 15.7 16.6 19.7 20.7 22.9 25.4
28.0 29.7 32.8 33.8 36.4 37.2 38.6 40.2 42.1 43.4 43.9 44.5 48.0 49.6 -10
```
(-10 is a special setting which in practice equals a gain of around 57)

---

## Configure location

Use this command specifying latitude, then longitude:

```
sudo readsb-set-location 50.12344 10.23429
```

## Check the log:

```
sudo journalctl --no-pager -u readsb
```

## Change the configuration:

```
sudo nano /etc/default/readsb
```
make changes, save with Ctrl-O and enter, exit with Ctrl-X
then restart the service:
```
sudo systemctl restart readsb
```
For available options see:
```
readsb --help
```

## airspy-conf
If you have an airspy, just run the airspy-conf script after installing readsb, DON'T add extra connection in readsb the data is fed into readsb by airspy_adsb.
https://github.com/wiedehopf/airspy-conf#airspy-conf


## Remote data source (radarcape or similar): Configure net-only and a receiver with another IP address as a data source

```
sudo sed -i -e 's/RECEIVER_OPTIONS.*/RECEIVER_OPTIONS="--net-only --net-connector 192.168.2.7,20005,beast_in"/' /etc/default/readsb
sudo systemctl restart readsb
```

Change 192.168.2.7 to the correct IP address and the port 20005 if the beast data are available on another port.

DON'T connect to 127.0.0.1:30005, that will create a data loop.

## Uninstall

```
sudo apt remove readsb
```

Note that this script might have changed the fr24feed and rbfeeder configuration.
Those configurations won't be restored by the uninstall, you'll have to reconfigure them yourself if you want to use the builtin decoder of either of them.
I'd recommend against that, if readsb for some reason doesn't work for you or causes issues and that's the reason for the uninstall, try dump1090-fa: https://github.com/wiedehopf/adsb-scripts/wiki/Automatic-installation-for-dump1090-fa


## Updating the aircraft DB used by /radar

```
cd /tmp
wget -O mic-protobuf.zip https://github.com/Mictronics/readsb-protobuf/archive/dev.zip
rm -r readsb-protobuf-dev                                     
unzip mic-protobuf.zip
sudo cp -a readsb-protobuf-dev/webapp/src/db/* /usr/share/readsb/html/db
rm -r mic-protobuf.zip readsb-protobuf-dev
```
Note that the protobuf version we get the update DB from is the current development of readsb by Mictronics.
Unfortunately readsb-protobuf does not work with tar1090/graphs1090. If you don't care for those two, give Mictronics new version a try: https://github.com/Mictronics/readsb-protobuf/
Note you'll have to compile / install yourself, no install script.