# Turing PI RK1 Setup

Install and setup for [talos](https://factory.talos.dev) on [Turing PI RK1](https://docs.turingpi.com/docs/) nodes, on [TuringPI 2.5](https://turingpi.com/product/turing-pi-2-5/).

## Configure, Download and install Talos Linux image

Documented into two parts, configuring and downloading the Talos image and installation steps for the RK1.

### Configure and Download Talos Linux image

Create an image to install on the RK1 nodes from the [talos factory](https://factory.talos.dev/) web site. Use the below guide on how to configure the image to download and install on the nodes.

1) Hardware Type: Select *Single Board Computer*
2) Choose Talos Linux Version: By default the *latest available* is pre-selected from the drop down menu.
3) Single Board Computer: Select *Turing RK1*
    > **Note**: It is possible to skip the first three steps by using the crafted URL with the first three options pre-selected. This will take the factory page directly to selecting the talos version page [https://factory.talos.dev/?arch=arm64&board=turingrk1&platform=metal&target=sbc](https://factory.talos.dev/?arch=arm64&board=turingrk1&platform=metal&target=sbc)
4) System Extensions: Select `siderolabs/rockchip-rknn` if planning on using the npu found in turing RK1. `siderolabs/iscsi-tool` if planning on using Longhorn storage for the cluster. Full list of modules for customization below:
    > - siderolabs/binfmt-misc
    > - siderolabs/btrfs
    > - siderolabs/fuse3
    > - siderolabs/glibc
    > - **_siderolabs/iscsi-tools_** needed for [Longhorn](https://docs.siderolabs.com/kubernetes-guides/csi/longhorn)
    > - siderolabs/nfs-utils
    > - siderolabs/nfsd
    > - siderolabs/nfsrahead
    > - siderolabs/nvme-cli
    > - siderolabs/rockchip-rknn
    > - **_siderolabs/util-linux-tools_** Needed for [Longhorn](https://docs.siderolabs.com/kubernetes-guides/csi/longhorn)\
    > \
    > **NOTE:** There are issues with zfs booting up on RK1, not selected for the moment.
5) Download the image file created. E.g. ``curl -LO <url>``.

### Install Talos on Turing RK1 nodes

If the [tpi cli](https://github.com/turing-machines/tpi) is installed on your local machine, the install can be done from your local machine. Else, copy the talos image to the BMC and run the install steps from the BMC.

> **NOTE:** Step to copy image file to the mounted `/mnt/sdcard` directory on turing pi.
>
>```sh
> scp Downloads/metal-arm64.raw.xz turingpi:/mnt/sdcard
> ```

1) Power down all the nodes: ``tpi power off``
2) Verify nodes are powered down: ``tpi power status``
3) Install the image on each node: ``for n in 1 2 3 4; do tpi flash -i metal-arm64.raw.xz -n ${n} && echo "Completed flashing on node ${n}"; done``
4) View the OS startup logs to identify the IPs for the nodes. This can be done using ``tpi uart``or by logging into the BMC and using ``picocom`` (which supports interaction). Alternatively the IPs for the nodes can be pre-configured (by having the DHCP server is assigning known IPs) based on the MAC address. Power on the nodes using ``tpi power on``, check the status of the nodes using ``tpi power status``.

    ```sh
    # To view the OS startup log using tpi uart
    tpi uart get -n <node>
    # To view the OS startup log using picocom, see https://docs.turingpi.com/docs/tpi-uart#using-picocom to identify the appropriate tty terminal identifier.
    ssh root@turingpi
    picocom -b 115200 /dev/ttyS<> 
    tpi power on
    tpi power status
    ```

    > **NOTE:** For node 1, if it does not boot up, or if no log messages are visible  - run the command ``tpi advanced normal --node 1``

## Configure K8s on Talos

1) Create the cluster configuration files to manage the configuration of the nodes in our cluster. Create a file e.g.  ``local-cluster/cluster-config.env`` to manage the cluster configuration settings. In the file, set the variables which will be sourced into the shell and used with ``talosctl``:

    - ``CONTROL_PLANE_IPS``: IP list of the control plane nodes.
    - ``WORKER_IPS``: IP list of the worker nodes.
    - ``CLUSTER_VIP``: The virtual IP which will provide high availability that will be used to access the cluster. This will help with high availability when configuring multiple control plane nodes.
    - ``CLUSTER_NAME``: The name given to this cluster.

    At this point, it is best to decide on the high availability configuration that the cluster will use. The [talos production guide](https://docs.siderolabs.com/talos/latest/getting-started/prodnotes) suggests using 3 nodes for the control plane (based on v1.13).

    ```sh
    export CONTROL_PLANE_IP=(xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx)
    export WORKER_IPS=(xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx)
    export CLUSTER_NODES=(${CONTROL_PLANE_IPS[@]} ${WORKER_IPS[@]})
    export CLUSTER_VIP=xxx.xxx.xxx.xxx
    export CLUSTER_NAME=xxxxxxxx
    export CLUSTER_DNS_NAME=xxx.xxx.xxx

    # For when upgrading, note the image hash is consistent across version. This is based on the System Extensions selected during install, the tag identifies the version.
    export TALOS_IMAGE="factory.talos.dev/metal-installer/<unique hash for System Extensions selected during initial image configuration>:v<Talos version>"

    # To be used after after configuration on the nodes
    export TALOSCONFIG=$(find -L ${PWD} -type f -name "talosconfig")
    ```

    > **Note:** For my 4 node *sandbox* cluster, I configured 2 nodes as the control plane and 2 nodes as workers. I will also allow scheduling of workloads other than the Kubernetes control plane on the control plane nodes. This requires creating a configuration file as documented on [xphyr.net](https://xphyr.net/post/kubernetes_using_turingpi_talos_and_rk1/#creating-a-config-file) e.g. ``local-cluster/control-plane-patch.yaml``. The contents of the file is documented below for convenience. This configuration also specifies the virtual IP that will be shared across the control nodes, the install disk for the OS and the mount disk for Longhorn. Change as necessary after confirming the values (e.g. install disk, nvme disk, interface, etc).

    ```control-plane-patch.yaml
    machine:
      kubelet:
        extraArgs:
          rotate-server-certificates: true
      network:
        interfaces:
        - interface: end0
          dhcp: true
          vip:
            ip: xxx.xxx.xxx.xxx
      install:
        disk: /dev/mmcblk0
    cluster:
        allowSchedulingOnControlPlanes: true
        extraManifests:
          - https://raw.githubusercontent.com/alex1989hu/kubelet-serving-cert-approver/main/deploy/standalone-install.yaml
          - https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
    ```

    Similar to the ``local-cluster/control-plane-patch.yaml``create a ``worker-patch.yaml`` to specify any extra configuration(s).

    ```worker-patch.yaml
    machine:
      kubelet:
        extraArgs:
          rotate-server-certificates: true
      install:
        disk: /dev/mmcblk0
    ```

    > **Note:** There is additional configuration present above that will enable the Kubernetes metrics server, which makes available the Headlamp Dashboard configured later on. Remove the ``kubelet.extraArgs`` and ``cluster.extraManifests`` sections above to skip this.

2) Use ``talsoctl`` to verify the hardware configuration of the nodes. Source the variables setup in the ``local-cluster/cluster-config.env``file to use to interact with the nodes. Run the ``talosctl`` command with the arguments ``get disks`` to list the disks on a node, and the arguments ``get links`` to list the interfaces on the node. E.g.

    ```sh
    source ./local-cluster/cluster-config.env
    for nip in ${CLUSTER_NODES[@]}; do
      echo "Checking disks and links on ${nip}"
      talosctl get disks --insecure -n ${nip}
      talosctl get links --insecure -n ${nip}
    done
    ```

    > **NOTE:** verify the content(s) of the ``local-cluster/control-plane-patch.yaml`` based on the output of the ``get disks``and ``get links``commands above.

3) Generate the secrets bundle, this file contains the cryptographic keys, certificates, and tokens needed to secure the Talos Linux cluster.

    ```sh
    talosctl gen secrets -o local-cluster/secrets.yaml
    ```

4) Generate the machine configuration files.

    ```sh
    talosctl gen config \
      ${CLUSTER_NAME} https://${CLUSTER_VIP}:6443 \
      --with-secrets local-cluster/secrets.yaml \
      --config-patch-control-plane @local-cluster/control-plane-patch.yaml \
      --config-patch-worker        @local-cluster/worker-patch.yaml \
      --dns-domain ${CLUSTER_DNS_DOMAIN} \
      --output local-cluster \
      --additional-sans $(echo ${CLUSTER_NODES[@]} ${CLUSTER_VIP} | tr -s ' ' ',')
    ```

    > **Note:** After generating the configuration files, review the contents of the file to ensure they are correct. E.g. the install disk is specified correctly, etc. If the content of the files are in-correct, make the necessary change(s) to the patch files and re-run the command with the ``--force`` flag.

5) After verifying the contents of the files, apply the configuration changes to the cluster based on the machine type. First set the ``TALOSCONFIG``variable to point to the generated ``talosconfig`` file.

    ```sh
    export TALOSCONFIG=${PWD}/local-cluster/talosconfig
    ```

    For control plane nodes use the below:

    ```sh
    for ip in "${CONTROL_PLANE_IPS[@]}"; do
      echo "=== Applying configuration to node $ip ==="
      talosctl apply-config --insecure \
        --nodes $ip \
        --file local-cluster/controlplane.yaml
      echo "Configuration applied to $ip"
      echo ""
    done
    ```

    For worker nodes use the below:

    ```sh
    for ip in "${WORKER_IPS[@]}"; do
      echo "=== Applying configuration to node $ip ==="
      talosctl apply-config --insecure \
        --nodes $ip \
        --file local-cluster/worker.yaml
      echo "Configuration applied to $ip"
      echo ""
    done
    ```

    If this is the first time starting up the nodes on the cluster execute the bootstrap command on the first node in the control plane ``talosctl bootstrap --nodes ${CONTROL_PLANE_IPS[0]} --endpoints ${CONTROL_PLANE_IPS[0]}``.

6) Add the cluster endpoint and nodes to the cluster config file. ``talosctl config endpoint ${CLUSTER_VIP}``, ``talosctl config node ${CONTROL_PLANE_IPS[@]} ${WORKER_IPS[@]}``

7) After applying the changes, wait for a few seconds and then check the status of the install ``talosctl health --nodes ${CLUSTER_VIP} --endpoints ${CLUSTER_VIP}``. ``talosctl dashboard``

### Upgrading Talos Linux

Setup the variable ``TALOS_IMAGE`` with the tag version of the Talos Linux version to upgrade to.

```sh
talosctl upgrade -n ${NODE_IP} --image ${TALOS_IMAGE}
```

To upgrade Talos on all the nodes in the cluster run the command:

```sh
for ip in "${CLUSTER_NODES[@]}"; do
  echo "=== Upgrading node $ip ==="
  talosctl upgrade -n ${ip} --image ${TALOS_IMAGE}
  echo ""
done
````

### Upgrading k8s on Talos

Check the Talos versions supported K8s version E.g. [For v1.14 of Talos](https://docs.siderolabs.com/talos/v1.14/getting-started/support-matrix). Change the URL as appropriate for the Talos version.

Start by running the upgrade-k8s command with the ``--dry-run`` flag. Omit the ``--dry-run``flag to perform the actual update.

**NOTE: The command only needs to be sent to the controller node, it will upgrade kubernetes on all the nodes in the cluster.**

```sh
talosctl --nodes ${CONTROL_PLAN_IPS[0]} upgrade-k8s --to <version> --dry-run
```

## Longhorn storage configuration

We are going to install Longhorn v2 on the NVMe disks attached to the RK1 nodes. Begin by creating the ``RawVolumeConfig`` which will identify an unformatted partition on the disk and exposes it at a path for the OS (Talos). In our case, we are going to look for the nvme disks on the RK1 nodes. The below will identify the disks on the nodes configured in our cluster.

```sh
for ip in "${CLUSTER_NODES[@]}"; do
  echo "=== Retrieving disks on node $ip ==="
  talosctl get disks --nodes $ip | grep -E '^NODE|(^|[^[:alnum:]_])nvme([^[:alnum:]_]|$)'
  echo ""
done
```

Review the output of the ``talosctl disk`` command to describe the ``RawVolumeConfig`` machine configuration patch. The ``RawVolumeConfig`` describes the raw disks longhorn will use, talos leaves the partition unformatted and exposes it at the stable symlink in the pattern ``/dev/disk/by-partlabel/r-<name>``. The name attribute is based on the ``name`` as defined in the machine configuration patch file. For the RK1 nodes the longhorn configuration is described in ``longhorn-raw-disk.yaml``.

```longhorn-raw-disk.yaml
apiVersion: v1alpha1
kind: RawVolumeConfig
name: longhorn
provisioning:
  diskSelector:
    match: disk.transport == 'nvme' && !system_disk
  minSize: 200GiB
  grow: true
```

Create a second machine configuration patch that reserves huge pages and loads the kernel modules required by SPDK.

```longhorn-v2-engine.yaml
apiVersion: v1alpha1
kind: SysctlConfig
params:
    vm.nr_hugepages: "1024"
---
apiVersion: v1alpha1
kind: KernelModuleConfig
name: nvme_tcp
---
apiVersion: v1alpha1
kind: KernelModuleConfig
name: vfio_pci
---
apiVersion: v1alpha1
kind: KernelModuleConfig
name: uio_pci_generic
---
apiVersion: v1alpha1
kind: KernelModuleConfig
name: ublk_drv
```

Identify the worker nodes that will provide storage to Longhorn, add one entry per worker node that will provide storage to Longhorn:

```sh
for ip in "${CLUSTER_NODES[@]}"; do
  echo "=== Retrieving disks on node $ip ==="
  talosctl patch machineconfig -n "${ip}" \
    --patch @longhorn-raw-disk.yaml \
    --patch @longhorn-v2-engine.yaml
done
```

Reboot the node(s) to apply the configuration:

```sh
for ip in "${CLUSTER_NODES[@]}"; do
  echo "=== Rebooting node $ip ==="
  talosctl reboot -n "$ip"
done
```

After the nodes come back up, confirm the huge pages were allocated:

```sh
for ip in "${CLUSTER_NODES[@]}"; do
  echo "=== Checking huge pages on node $ip ==="
  talosctl read /proc/meminfo -n ${ip} | grep -i hugepages_total
done
```

You should see ``HugePages_Total: 1024``. Then confirm Kubernetes is exposing the huge pages as a schedulable resource:

```sh
for k8node in $(kubectl get nodes -o jsonpath="{.items[*].metadata.name}"); do
  echo "=== Checking huge pages on node ${k8node} ==="
  kubectl describe node ${k8node} | grep "hugepages-2Mi:"
done
```

You should see:

```sh
  hugepages-2Mi:      2Gi
  hugepages-2Mi:      2Gi
```

Then confirm the raw partition was provisioned (note the r- prefix on the volume name):

```sh
DISK_VOLUME_NAME=$(grep "^name:" `find -L ${PWD} -iname "longhorn-raw-disk.yaml"` | cut -d ':' -f2 | tr -d ' ')
for ip in "${CLUSTER_NODES[@]}"; do
  echo "=== Checking huge pages on ip ${ip} ==="
  talosctl get volumestatus r-${DISK_VOLUME_NAME} -n ${ip}
done
```

### Miscellaneous

The ``talosctl read`` command can be used to view information about the physical node. E.g. ``talosctl read /proc/meminfo -n xxx.xxx.xxx.xx`` will print out the memory details about the specified node. Or similarly ``talosctl read /proc/cpuinfo -n xxx.xxx.xxx.xxx``.

View the details of the nodes using kubectl (including talos version) ``kubectl get nodes -o wide``.

To list the files in a directory ``talosctl list -n xxx.xxx.xxx.xxx /etc/``.  List files with details (size, permissions, timestamps) ``talosctl list -n xxx.xxx.xxx.xxx /etc/ -l``.  To list the files in a directory recursively ``talosctl list -n xxx.xxx.xxx.xxx /etc/ -r``.

## Acknowledgements

- [https://xphyr.net/post/kubernetes_using_turingpi_talos_and_rk1/](https://xphyr.net/post/kubernetes_using_turingpi_talos_and_rk1/)
- [https://docs.siderolabs.com/talos/v1.13/getting-started/getting-started](https://docs.siderolabs.com/talos/v1.13/getting-started/getting-started)
- [https://hackaday.com/2024/12/09/finally-putting-the-rk1-through-its-paces/](https://hackaday.com/2024/12/09/finally-putting-the-rk1-through-its-paces/)
- [https://piergorelli.com/blog/how-to-buld-a-desktop-kubernetescluster-with-turing-pi2-part-1/](https://piergorelli.com/blog/how-to-buld-a-desktop-kubernetescluster-with-turing-pi2-part-1/)
- [https://docs.siderolabs.com/kubernetes-guides/csi/longhorn#v2-data-engine](https://docs.siderolabs.com/kubernetes-guides/csi/longhorn#v2-data-engine)
