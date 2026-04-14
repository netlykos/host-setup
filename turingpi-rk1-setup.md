# Turing PI RK1 Setup

Notes on how to install and setup [telos](https://factory.talos.dev) on (Turing PI RK1)[https://docs.turingpi.com/docs/] instances.

## Download and install Telos Linux

Go to the [talos facotyr](https://factory.talos.dev/) web site and select bare-metal. Then click through the prompts selecting the below modules:

- binfmt-misc
- btrfs
- fuse3
- glibc
- iscsi-tools
- nfs-utils
- nfsd
- nfsrahead
- nvme-cli
- util-linux-tools
- zfs

Once created, download the resulting image file. Then copy the dowwnloaded binary file to the SD Card partition on the TuringPi BMC.

```sh
scp Downloads/telos-metal-arm64.v1.12.6.raw.xz turingpi:/mnt/sdcard
```

Once copied over to the BMC, login to the BMC node, then uncompress the file and flash the image to the Turing RK1 nodes. _NOTE: ensure that all the nodes are powered down_. 

```sh
ssh turingpi
cd /mnt/sdcard
xz -d telos-metal-arm64.v1.12.6.raw.xz
tpi power off
tpi power status
for node in 1 2 3 4; do echo "Working on node ${node}" && tpi flash -l -i /mnt/sdcard/telos-metal-arm64.v1.12.6.raw -n ${node} && echo "Flashed node ${node}"; done
```

After flashing the telos firmeware to the RK1 nodes, power on the nodes and then check the IP assigned to each node. _NOTE: wait a few seconds before checking the IP assigned to each node._

```sh
tpi power on
tpi power status
for node in 1 2 3 4; do echo "Checking IP for ${node}" && tpi uart -n ${node} get | grep  && echo "Flashed node ${node}"; done
```

```sh
tpi advanced normal --node 1
```

