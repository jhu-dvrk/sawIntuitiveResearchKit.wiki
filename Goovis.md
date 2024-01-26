
## Links

https://www.amazon.com/GOOVIS-G3-Max-Most-Advanced-OLED-3D-Cinematic-Head-Mounted-Display/dp/B0CGJDQCT2

## udev rules

`lsusb -vvv | less` to find vendor, product and path.  Search for "GOOVIS".

```sh
sudo mkdir -p /etc/udev/rules.d # create a directory if needed
cd
echo 'SUBSYSTEM=="hidraw", ATTRS{idVendor}=="880a", ATTRS{idProduct}=="3501", GROUP="users", MODE="0666"' > ~/80-goovis.rules # create the rule
sudo mv ~/80-goovis.rules /etc/udev/rules.d/80-goovis.rules  # move the rule in the proper directory
sudo udevadm control --reload-rules # apply new rules
sudo udevadm trigger # to trigger the rules
```

To test/debug, `udevadm test $(udevadm info -q path -n /dev/hidraw0)`

```sh
gst-launch-1.0   decklinkvideosrc device-number=0 connection=sdi ! deinterlace ! glimagesink force-aspect-ratio=false
```