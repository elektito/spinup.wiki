## General usage:

    spinup [create] descriptors [-- descriptors]...

Descriptors are any number of the following:

 - OS descriptor: `ubuntu`, `coreos`, `centos`
 - Memory descriptor: `2G`, `2048M`
 - CPU descriptor: `4cpus`
 - Identifier: `:foobar`

## Sample usage

This will launch three machines: an Ubuntu machine with 2GiB of RAM and 2 CPUs, a CoreOS machine with 2GiB of RAM and one CPU, and a CoreOS machine with 4GiB of RAM and 6 CPUs.

    spinup 2G 2cpus -- ubuntu 2G 1cpus -- coreos 4G 6cpus