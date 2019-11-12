Includes the following:


* [[Automatic installation for dump1090-fa]] (also configures fr24feed to work with dump1090-fa)

* [[Automatic gain optimization for dump1090-fa]]

* [Retro interface for dump1090-fa](https://github.com/wiedehopf/dump1090-retro-html#dump1090-retro-html)

* [Improved interface tar1090](https://github.com/wiedehopf/tar1090#tar1090)

Components can be also installed/removed separately using the install/uninstall commands to be found via the above links for the components.

## Install
```
sudo bash -c "$(wget -q -O - raw.githubusercontent.com/wiedehopf/adsb-scripts/master/install-complete.sh)"
sudo reboot
```

The reboot isn't always necessary, but it might be necessary due to the udev rules.

### Configuring location

Use this command specifying latitude, then longitude:

```
sudo dump1090-fa-set-location 50.12344 10.23429
```

**Note:** If you have your location configured on flightaware, that location takes precedence!

OR manually:
<details><summary>expand/collapse</summary>
<p>

```
sudo nano /etc/default/dump1090-fa
```

Add lat and lon to the decoder options line like in the following example:
```
DECODER_OPTIONS="--lat 50.1 --lon 10.0 --max-range 360"
```

Ctrl-o and enter to save, Ctrl-x to exit

Then restart dump1090-fa to apply the settings:
```
sudo systemctl restart dump1090-fa
```
</p>
</details>

## Disable automatic gain optimization

```
sudo systemctl disable --now dump1090-fa-autogain.timer
```


## Uninstall
```
sudo bash -c "$(wget -q -O - https://raw.githubusercontent.com/wiedehopf/adsb-scripts/master/uninstall-complete.sh)"
```

## Three different webinterfaces available:
/tar1090
![tar1090](https://raw.githubusercontent.com/wiedehopf/tar1090/screenshots/screenshot3.png)
/dump1090
![retro](https://raw.githubusercontent.com/wiedehopf/adsb-wiki/images/screenshots/dump1090-fa-retro.png)
/dump1090-fa
![SkyView](https://raw.githubusercontent.com/wiedehopf/adsb-wiki/images/screenshots/dump1090-fa.png)