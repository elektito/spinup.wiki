Spinup let's you quickly and easily spawn new virtual machines. Some sample usages:

    $ spinup

Creates a new VM with default settings.

    $ spinup 4096M 4cpus

Creates a VM with 4GB of RAM and 4 CPU cores.

    $ spinup centos

Creates a CentOS VM.

    $ spinup 1024M -- 2048M -- 512M

Creates three virtual machines with 1GB, 2GB and 512MB of RAM respectively.

    $ spinup 10.0.20.20/16 192.168.100.100/24 dhcp 0.0.0.0

Creates a VM with four extra network interfaces, the first two are configured with 10.0.20.20/16 and 192.168.100.100/24 IP addresses while the third is configured to use DHCP and the fourth is unconfigured.