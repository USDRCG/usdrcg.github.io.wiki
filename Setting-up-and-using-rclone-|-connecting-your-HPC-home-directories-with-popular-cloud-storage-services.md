[To USD Welcome Wagon site](http://usdrcg.github.io/WelcomeWagonHome.html)

# rclone

This software syncs your HPC directory with many popular cloud storage services. Here we will cover instructions for Google Drive, OneDrive and DropBox. If you need to use another service, you can consult the documentation found on [rclone's website](https://rclone.org/docs/) or you may contact us for assistance.

## Quick Set-up and Configuration

First, we need to add rclone to your path. You can also check to make sure you're sourcing the correct file using the _which_ command.

     [Wendi.Sapp@login-0-0 ~]$ source /share/apps/rclone/env.sh
     [Wendi.Sapp@login-0-0 ~]$ which rclone
     /share/apps/rclone/rclone

## Usage

### For Google Drive

If you wish to have a separate directory which will contain your Google Drive, make it and navigate there before continuing. For example:

    [Wendi.Sapp@login-0-0 ~]$ mkdir rclone_GoogleDrive
    [Wendi.Sapp@login-0-0 ~]$ cd rclone_GoogleDrive/

Next, run the rclone configuration. A prompt will notify you that no remote connections exist. To set up a new connection, type _n_.

    [Wendi.Sapp@login-0-0 rclone_GoogleDrive]$ rclone config
    2017/04/09 18:08:27 NOTICE: Config file "/home/Wendi.Sapp/.config/rclone/rclone.conf" not found - using defaults
    No remotes found - make a new one
    n) New remote
    r) Rename remote
    c) Copy remote
    s) Set configuration password
    q) Quit config
    n/r/c/s/q> n

A lot of information will populate the screen. The first will be a list of available services. In this section, we will choose #7, Google Drive.

    name> remote
    Type of storage to configure.
    Choose a number from below, or type in your own value
     1 / Amazon Drive
       \ "amazon cloud drive"
     2 / Amazon S3 (also Dreamhost, Ceph, Minio)
       \ "s3"
     3 / Backblaze B2
       \ "b2"
     4 / Dropbox
       \ "dropbox"
     5 / Encrypt/Decrypt a remote
       \ "crypt"
     6 / Google Cloud Storage (this is not Google Drive)
       \ "google cloud storage"
     7 / Google Drive
       \ "drive"
     8 / Hubic
       \ "hubic"
     9 / Local Disk
       \ "local"
    10 / Microsoft OneDrive
       \ "onedrive"
    11 / Openstack Swift (Rackspace Cloud Files, Memset Memstore, OVH)
       \ "swift"
    12 / SSH/SFTP Connection
       \ "sftp"
    13 / Yandex Disk
       \ "yandex"
    Storage> 7


