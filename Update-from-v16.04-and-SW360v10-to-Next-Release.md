We are covering the update for ubuntu here, because that is our main / agreed base system for running sw360. sw360 may run on a varienty of other linux distributions or OSes such as macosx, but in order to avoid problem we agreed on having a reference OS, which are the ubuntu long term releases.

With the update to Java 11, we upgraded from Ubuntu 16.04 to Ubuntu 18.04, both LTS version. This OS is used for example by the https://github.com/sw360/sw360vagrant project.

So the update covers the following:

| orign  | target  |
|---|---|
| Ubuntu 16.04 LTS  | Ubuntu 18.04 LTS  |
| CoucbdDB 1.X (comes with Ubuntu)  | CouchDB 2.X (not with Ubuntu anymore) |
| Postgresql 9.X (comes with Ubuntu)  | Postgresql 10.X  (comes with Ubuntu)  |
| OpenJDK 8 (comes with Ubuntu) | openJDK 11 (comes with Ubuntu) |


### Initial steps

In order to "calibrate the system" just run the update / upgrade cycle once:

`# apt update`

`# apt upgrade`

### Ubuntu Release Upgrade

There is maybe the remark to overwrite the current apache configuration. We propose to keep the currently installed apache files.

`# sudo do-release-upgrade`

Answer "yes" for the download of packages and also confirm the update of the glibc, of course. Update the `system.conf`(install maintainer's version), depending on if you actually edited this. Some for `sysctl.conf`.

