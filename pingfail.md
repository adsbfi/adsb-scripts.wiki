Reboot the computer when the internet can't be reached.


### Installation:

```
sudo bash -c "$(wget -q -O - raw.githubusercontent.com/wiedehopf/adsb-scripts/master/pingfail-install.sh)"
```

### Deactivate:

```
sudo systemctl disable --now pingfail
```