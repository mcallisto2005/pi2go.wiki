Use `sudo blkid` to find where the SD card is located

From SD to PC

```
sudo dd bs=4M if=/dev/sdb | gzip > /home/michele/image`date +%d%m%y`.gz
```


From PC to SD

```
gzip -dc /home/your_username/image.gz | sudo dd bs=4M of=/dev/sdb
```