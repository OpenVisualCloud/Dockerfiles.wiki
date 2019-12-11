### Datatime/Timezone
#### Error Code: InRelease is not valid yet (invalid for another 57min 0s). Updates for this repository will not be applied.
Make sure your host datetime and timezone are configured properly, typically build issue related to datatime and timezone looks like below:
```bash
Step 91/96 : RUN DEBIAN_FRONTEND=noninteractive apt-get update && apt-get install -y -q --no-install-recommends libass-dev libfreetype6-dev zlib1g-dev libssl-dev
---> Running in 4edb79266250
Get:1 http://security.ubuntu.com/ubuntu bionic-security InRelease [88.7 kB]
Get:2 http://archive.ubuntu.com/ubuntu bionic InRelease [242 kB]
Get:3 http://archive.ubuntu.com/ubuntu bionic-updates InRelease [88.7 kB]
Get:4 http://archive.ubuntu.com/ubuntu bionic-backports InRelease [74.6 kB]
Reading package lists...
E: Release file for http://security.ubuntu.com/ubuntu/dists/bionic-security/InRelease is not valid yet (invalid for another 57min 0s). Updates for this repository will not be applied.
E: Release file for http://archive.ubuntu.com/ubuntu/dists/bionic-updates/InRelease is not valid yet (invalid for another 1h 17min 47s). Updates for this repository will not be applied.
The command '/bin/sh -c DEBIAN_FRONTEND=noninteractive apt-get update && apt-get install -y -q --no-install-recommends libass-dev libfreetype6-dev zlib1g-dev libssl-dev' returned a non-zero code: 100
Xeon/ubuntu-18.04/analytics/ffmpeg/CMakeFiles/build_xeon_dldt_ffmpeg_ubuntu1804.dir/build.make:57: recipe for target 'Xeon/ubuntu-18.04/analytics/ffmpeg/CMakeFiles/build_xeon_dldt_ffmpeg_ubuntu1804' failed
make[2]: *** [Xeon/ubuntu-18.04/analytics/ffmpeg/CMakeFiles/build_xeon_dldt_ffmpeg_ubuntu1804] Error 100
CMakeFiles/Makefile2:5858: recipe for target 'Xeon/ubuntu-18.04/analytics/ffmpeg/CMakeFiles/build_xeon_dldt_ffmpeg_ubuntu1804.dir/all' failed
make[1]: *** [Xeon/ubuntu-18.04/analytics/ffmpeg/CMakeFiles/build_xeon_dldt_ffmpeg_ubuntu1804.dir/all] Error 2
Makefile:94: recipe for target 'all' failed
make: *** [all] Error 2

```
Use below commands to simpliy fix datatime and timezone issue, or refert to the [instructions](https://www.digitalocean.com/community/tutorials/how-to-set-up-time-synchronization-on-ubuntu-18-04) for more BKMs related to datatime and timezone setup.
* Check datetime and timezone:
```
date
```
* Change datetime:
```
sudo date -s "Dec 10 2019 15:54:00"
```
* List timezone:
```
sudo timedatectl list-timezones
```
* Change timezone:
```
sudo timedatectl set-timezone America/Los_Angele
```