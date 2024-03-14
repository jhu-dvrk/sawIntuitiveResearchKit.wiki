
## Links

https://www.amazon.com/GOOVIS-G3-Max-Most-Advanced-OLED-3D-Cinematic-Head-Mounted-Display/dp/B0CGJDQCT2

Head mounted display with dual QHD monitors (2560×1440).  The two monitors can slide side-way to adjust to the user's baseline.  There are also adjustments so users can remove their glasses.  Other features:
* Supports HDMI-3D.  We don't have any code for this.
* Supports 3D using a single QHD channel with side-by-side images.  The image is split into left and right channels 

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