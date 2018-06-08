This tutorial was tested with Quectel UC20 LTE module and ZTE ME3630.

Network Manager will automatically handle different kind of connection and switch between them if one goes down.

Let's remove connman and install NetworkManager.

```bash
systemctl disable connman
systemctl stop connman
dhclient -r
dhclient eth0
apt-get remote connman
apt-get install network-manager modemmanager
systemctl stop dnqmasq
systemctl disable dnsmasq
systemctl enable NetworkManager-dispatcher.service
reboot
```

Check if the modem is detected:

`mmcli -L`

If you see a modem correctly, run:

`nmcli dev`

and check if you have a cdc-wdmx device, or a ttyUSBx device.

Add the gsm connection:

```bash
nmcli con add type gsm ifname cdc-wdm0 con-name <connection_name> apn <apn>

or

nmcli con add type gsm ifname ttyUSB1 con-name 4G apn ibox.tim.it

then

nmcli r wwan on
```

### Reset PCIE module during reboot

During reboot some PCIE modules get stuck, we need to manually toggle the enable PIN at boot.

```
vi /usr/bin/reboot_pcie
```

```bash
# !/bin/sh
echo 64 > /sys/class/gpio/export
cd /sys/class/gpio/gpio64
echo out > direction
echo 0 > value
sleep 0.5
echo 1 > value
```

`vi /etc/systemd/system/pcie.service`

```bash
[Unit]
Description=reboot pcie
Wants=network-pre.target
Before=network-pre.target

[Service]
ExecStart=/usr/bin/reboot_pcie
Type=oneshot

[Install]
WantedBy=multi-user.target
```

`systemctl enable pcie`

### Fix wired connection not handled

By default NetworkManager does not handle wired connections, so we need to do the following:

`vi /etc/network/interfaces`

Delete everything and put:

```
allow-hotplug eth0
iface eth0 inet dhcp
```

then edit

`vi /etc/NetworkManager/NetworkManager.conf`

and change

```bash
[ifupdown]
managed=false
```

to

```bash
[ifupdown]
managed=true
```

### Change connection priority

You should check if the connection priority fits, you requirements.

For example:

`nmcli c s "Wired connection 1" | grep connection`

by default you have autoconnect-priority: -999, that means that has the lowest priority.

To change it:

`nmcli c mod  "Wired connection 1" connection.autoconnect-priority 100`

### FAQ

#### Issues with ZTE:

Try to send the at command:

AT+ZSWITCH=X

on /dev/ttyUSB2 to switch internal mode.

#### Debugging Modem

`systemctl stop ModemManager && MmodemManager --debug`

### More

For more information check [NetworkManager documentation](https://developer.gnome.org/NetworkManager/stable/).