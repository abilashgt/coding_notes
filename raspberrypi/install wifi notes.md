Connect:

```
arp -a
arp -a | grep "b8:27"
```

Find wifi device:

```
lsusb | grep "TP-Link"
```

Install wifi driver
```
sudo apt update
sudo apt install -y git dkms build-essential raspberrypi-kernel-headers

git clone https://github.com/aircrack-ng/rtl8812au.git
cd rtl8812au

sudo make dkms_install

sudo reboot
```

Connect to wifi

```
ip link  # check if wifi interface is available
nmcli device wifi list # see wifi connections
nmcli device wifi connect "YOUR_WIFI_NAME" password "YOUR_PASSWORD" # connect
```