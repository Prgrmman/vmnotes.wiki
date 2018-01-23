## Making sure your environment is set up:
Part of the beauty of the lab is that is uses NFS and NIS to make interoperability between machines easier. I don't mess with NIS, but it is necessary to make sure NFS is mounted properly. To mount nfs, add the following line to /etc/fstab:

`10.128.0.2:/home/jterner1/  /home/jterner1  nfs defaults  0 0`

Then make the mountpoint /home/jterner1 using mkdir. Finally, mount it with `sudo mount -a`
If this is successful, you should see a colored bash prompt upon re-login.


## Setting up network bridge

## Building Qemu from source