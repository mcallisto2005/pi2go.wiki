Use `sudo blkid` to find where the SD card is located, example `dev/mmcblk0p2`

From SD to PC

```
sudo dd bs=4M if=/dev/mmcblk0p2 | gzip > /home/michele/image`date +%d%m%y`.gz
```


From PC to SD

```
gzip -dc /home/michele/image.gz | sudo dd bs=4M of=/dev/mmcblk0p2
```