## Making sure your environment is set up:
Part of the beauty of the lab is that is uses NFS and NIS to make interoperability between machines easier. I don't mess with NIS, but it is necessary to make sure NFS is mounted properly. To mount nfs, add the following line to /etc/fstab:

`10.128.0.2:/home/jterner1/  /home/jterner1  nfs defaults  0 0`

Then make the mountpoint /home/jterner1 using mkdir. Finally, mount it with `sudo mount -a`
If this is successful, you should see a colored bash prompt upon re-login.


## Setting up network bridge
When setting up a vm with migration in mind, we need to have a stable network configuration. This is done by creating a network bridge on the source and destination machines, creating a Linux tap device to the bridge, and then connecting the guest VM to the tap device. On the guest end, you need to assign it a static ip from a reserved subnet (there is a sheet for reserved subnets somewhere) as well as some other network stuff. All of this is done by editing `/etc/network/interfaces` on both the host and guest

### Host
This is an example of my host `/etc/network/interfaces`
```
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet manual

auto br0
iface br0 inet static                                                                                                                         
address 10.128.2.4
netmask 255.255.0.0
network 10.128.0.0
broadcast 10.128.255.255
gateway 10.128.0.1
domain osnet1.cs.binghamton.edu
search osnet1.cs.binghamton.edu
nameserver 10.128.0.1
bridge_ports eth0
bridge_fd 0
bridge_maxwait 0
bridge_stp off
```
Where the address is specific to the machine
### Guest
```
auto ens3 <~ name of the Ethernet card
iface ens3 inet static
address xx.xxx.x.x
netmask 255.255.0.0
broadcast 10.128.255.255
gateway 10.128.0.1

dns-nameservers 10.128.0.1
dns-search osnet1.cs.binghamton.edu
```
## Building Qemu from source
We are using qemu version 2.8.0, which we will install from source. Note: I am putting the code in in /src for now.
This follows the typical UNIX build process. However, it's important to set the proper configuration flags first:

`./configure --target-list=x86_64-softmmu`

followed by

`make && make install`

Note: the modified version of Qemu that we are using is 2.8.1.1, which contains a script called `run.sh`. This script is responsible for building the cscope and ctags database