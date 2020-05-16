## Features
- automatically reconfigures fr24feed (if installed)
- fixes read-only problem with pi24 image
- installs readsb
- makes it possible to change gain without editing a file
- configure location easily

## Installation

Paste or enter the following commands:

```
sudo bash -c "$(wget -q -O - https://raw.githubusercontent.com/wiedehopf/adsb-scripts/master/readsb-install.sh)"
```

If this is a fresh image, probably needs a reboot to get going:
```
sudo reboot
```


## Web Interface

- available at http://address-of-pi/radar
Optionally add other interfaces:
- https://github.com/wiedehopf/dump1090-retro-html#installation
- https://github.com/wiedehopf/tar1090#tar1090

## Change gain with provided helper:

Command:
```
sudo readsb-gain 42.1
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

## Remote data source (radarcape or similar): Configure net-only and a receiver with another IP address as a data source

```
sudo sed -i -e 's/RECEIVER_OPTIONS.*/RECEIVER_OPTIONS="--net-only --net-connector 192.168.2.7,30005,beast_in"/' /etc/default/readsb
sudo systemctl restart readsb
```

Change 192.168.2.7 to the correct IP address and the port 30005 if the beast data are available on another port.
