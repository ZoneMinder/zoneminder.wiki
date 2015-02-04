The following are the commands to get the current master branch from github and create a .deb

Run the following commands:

    apt-get install git devscripts autoconf automake debhelper dpatch libphp-serialization-perl libgnutls-dev libmysqlclient-dev libdbd-mysql-perl libdate-manip-perl libwww-perl libjpeg8-dev libpcre3-dev libavcodec-dev libavformat-dev libswscale-dev libavutil-dev libv4l-dev libbz2-dev libtool libsys-mmap-perl ffmpeg libnetpbm10-dev libavdevice-dev libdevice-serialport-perl libpcre3 libarchive-zip-perl libmime-lite-perl libjpeg8 dh-autoreconf
    apt-get install apache2 libapache2-mod-php5 php5 php5-mysql libphp-serialization-perl libdate-manip-perl libmime-lite-perl libmime-lite-perl mysql-client libwww-perl libarchive-tar-perl libarchive-zip-perl libdevice-serialport-perl libpcre3 libav-tools libmodule-load-perl libsys-mmap-perl libjson-any-perl netpbm libavdevice53 libjpeg8 zip libnet-sftp-foreign-perl libio-pty-perl libexpect-perl

For Ubuntu < 14.04 do
    apt-get install ffmpeg
For Ubuntu >= 14.04 do
    apt-get install libav-tools

    git clone git@github.com:ZoneMinder/ZoneMinder.git
    cd ZoneMinder
    ln -sf distros/ubuntu1204 debian
    debuild

You will get the following:
This package has a Debian revision number but there does not seem to be
an appropriate original tar file or .orig directory in the parent directory;
(expected one of zoneminder_1.27.1.orig.tar.gz, zoneminder_1.27.1.orig.tar.bz2,                                                                                            
zoneminder_1.27.1.orig.tar.lzma,  zoneminder_1.27.1.orig.tar.xz or ZoneMinder.orig)                                                                                        
continue anyway? (y/n) 

answer y

    cd ../
    sudo dpkg -i zoneminder_1.27.1-1_amd64.deb

The amd64 part will be different, depending on your architecture