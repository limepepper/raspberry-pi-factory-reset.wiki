
These are the prebuilt downloads.


| Description               | Release   | Image              | Size |  BitTorrent |
|--------------             |-----------|-----------|------------|---------------|
| Raspberry Pi OS Desktop   | 2021-05-07 |[part1](https://github.com/limepepper/raspberry-pi-factory-reset/releases/download/v1.1.3/2021-05-07-raspios-buster-armhf.restore.img_split.zip) [part2](https://github.com/limepepper/raspberry-pi-factory-reset/releases/download/v1.1.3/2021-05-07-raspios-buster-armhf.restore.img_split.z01) [part3](https://github.com/limepepper/raspberry-pi-factory-reset/releases/download/v1.1.3/2021-05-07-raspios-buster-armhf.restore.img_split.z02) | 1 GB, 1GB, 671 MB        | [magnet](magnet:?xt=urn:btih:17f65c4f63745e840e2ce6bee7837e1bf96d37de&dn=2021-05-07-raspios-buster-armhf-lite.restore.img.zip&tr=udp%3A%2F%2Ftracker.limepepper.co.uk%3A6969%2Fannounce)
| Raspberry Pi OS Lite      | 2021-05-07 |[2021-05-07-raspios-buster-armhf-lite](https://github.com/limepepper/raspberry-pi-factory-reset/releases/download/v1.1.2/2021-05-07-raspios-buster-armhf-lite.restore.img.zip) | 1.22 GB        |
| Raspberry Pi OS Lite       | 2021-03-04           | [2021-03-04-raspios-buster-armhf-lite](https://github.com/limepepper/raspberry-pi-factory-reset/releases/download/v0.1.1/2021-03-04-raspios-buster-armhf-lite.restore.img.zip)  | 1.22 GB       |
| Raspberry Pi OS Lite       | 2021-01-11           | [2021-01-11-raspios-buster-armhf-lite](https://github.com/limepepper/raspberry-pi-factory-reset/releases/download/v0.1/2021-01-11-raspios-buster-armhf-lite.restore.img.zip)  | 1.22 GB       |


## Note
Desktop images are split into 1GB chunks, due to limitations on size of files in github releases. To use the split archive, download all of the chunks and use the following steps to recreate the full image file.

1. download each of the split files


```
    wget https://github.com/limepepper/raspberry-pi-factory-reset/releases/download/v1.1.3/2021-05-07-raspios-buster-armhf.restore.img_split.zip
   wget https://github.com/limepepper/raspberry-pi-factory-reset/releases/download/v1.1.3/2021-05-07-raspios-buster-armhf.restore.img_split.z01
    wget https://github.com/limepepper/raspberry-pi-factory-reset/releases/download/v1.1.3/2021-05-07-raspios-buster-armhf.restore.img_split.z02
```

2. unzip the archive (unar tool handles the split archive correctly, unlike zip/unzip):

    `unar 2021-05-07-raspios-buster-armhf.restore.img_split.zip`




