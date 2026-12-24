# Turing PI RK1 Setup

Install and setup for [talos](https://factory.talos.dev) on [Turing PI RK1](https://docs.turingpi.com/docs/) hosts, installed on [TuringPI 2.5](https://turingpi.com/product/turing-pi-2-5/).

## Configure, Download and install Talos Linux image

Documented into multiple sections, configuring and downloading the Talos image, installation and configuration steps for the RK1.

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
    > - *siderolabs/iscsi-tools* needed for [Longhorn](https://docs.siderolabs.com/kubernetes-guides/csi/longhorn)
    > - siderolabs/nfs-utils
    > - siderolabs/nfsd
    > - siderolabs/nfsrahead
    > - siderolabs/nvme-cli
    > - siderolabs/rockchip-rknn
    > - *siderolabs/util-linux-tools* Needed for [Longhorn](https://docs.siderolabs.com/kubernetes-guides/csi/longhorn)\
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

## Configure Talos on RK1

1) Create the cluster configuration files to manage the configuration of the nodes in our cluster. This file will also setup the configuration file specific to a node, namely setting up the host name specific configurations. Create a file e.g.  ``${CLUSTER_CONFIG_DIR}/cluster-config.env`` to manage the cluster configuration settings. In the file, set the variables which will be sourced into the shell and used with ``talosctl``:

    - ``CLUSTER_CONFIG_DIR``: The directory where the cluster configuration files are stored.
    - ``CONTROL_PLANE_IPS``: IP list of the control plane nodes.
    - ``WORKER_IPS``: IP list of the worker nodes.
    - ``CLUSTER_VIP``: The virtual IP which will provide high availability that will be used to access the cluster. This will help with high availability when configuring multiple control plane nodes.
    - ``CLUSTER_NAME``: The name given to this cluster.

    At this point, it is best to decide on the high availability configuration that the cluster will use. The [talos production guide](https://docs.siderolabs.com/talos/latest/getting-started/prodnotes) suggests using 3 nodes for the control plane (based on v1.13).

    ```sh
    echo "Loading cluster configuration from ${BASH_SOURCE[0]}"
    export CLUSTER_CONFIG_DIR=$(dirname $(realpath ${BASH_SOURCE[0]}))
    export CONTROL_PLANE_IPS=(x.x.x.x x.x.x.x)
    export WORKER_IPS=(x.x.x.x x.x.x.x)
    export CLUSTER_VIP=xxx.xxx.xxx.xxx
    export CLUSTER_NAME=xxxxxxxx
    export CLUSTER_NODES=(${CONTROL_PLANE_IPS[@]} ${WORKER_IPS[@]})
    export CLUSTER_DNS_DOMAIN=${CLUSTER_NAME}.xxx.xxx

    # For when upgrading, note the image hash is consistent across version. This is based on the System Extensions selected during install, the tag identifies the version.
    export TALOS_IMAGE="factory.talos.dev/metal-installer/<unique hash for System Extensions selected during initial image configuration>:v<Talos version>"

    # To be used after after configuration on the nodes
    export TALOSCONFIG=$(find -L ${PWD} -type f -name "talosconfig")

    # To be used when upgrading Kubernetes on Talos
    export TALOS_K8S_VERSION=1.37.1

    # To be used to map a hostname to an IP
    unset hostmap
    declare -A hostmap
    hostmap[xxx.xxx.xxx.xxx]=host01.${CLUSTER_DNS_DOMAIN}
    hostmap[xxx.xxx.xxx.xxx]=host02.${CLUSTER_DNS_DOMAIN}
    hostmap[xxx.xxx.xxx.xxx]=host03.${CLUSTER_DNS_DOMAIN}
    hostmap[xxx.xxx.xxx.xxx]=host03.${CLUSTER_DNS_DOMAIN}

    # create a per host configuration file that we can use to set the IP and host name details
    for ip in ${!hostmap[@]}; do
      hostname=${hostmap[${ip}]}
      cat <<EOF > ${CLUSTER_CONFIG_DIR}/hostname-config-${ip}.yaml
    apiVersion: v1alpha1
    kind: HostnameConfig
    auto: off
    hostname: ${hostname}
    ---
    apiVersion: v1alpha1
    kind: StaticHostConfig
    name: ${ip}
    hostnames:
      - ${hostname%%.*}
      - ${hostname}
    EOF
    done

    # for use when setting up SANS
    export ADDITIONAL_SANS=$(echo ${CLUSTER_VIP} ${CLUSTER_DNS_DOMAIN} ${CLUSTER_NODES[@]} ${hostmap[@]} | tr -s ' ' ',')
    ```

    > **Note:** For my 4 node *sandbox* cluster, I configured 2 nodes as the control plane and 2 nodes as workers. I will also allow scheduling of workloads other than the Kubernetes control plane processes on the control plane nodes. This requires creating a configuration file as documented on [xphyr.net](https://xphyr.net/post/kubernetes_using_turingpi_talos_and_rk1/#creating-a-config-file) e.g. ``${CLUSTER_CONFIG_DIR}/control-plane-patch.yaml``. The contents of the file is documented below for convenience. This configuration specifies the virtual IP that will be shared across the control nodes, the install disk for the OS. Change as necessary after confirming the values (e.g. install disk, nvme disk, interface, etc).

    ```control-plane-patch.yaml
    machine:
      network:
        interfaces:
        - interface: end0
          dhcp: true
          vip:
            ip: xxx.xxx.xxx.xxx
    ```

    Similar to the ``${CLUSTER_CONFIG_DIR}/control-plane-patch.yaml``create a ``worker-patch.yaml`` to specify any extra configuration(s).

    ```worker-patch.yaml
    machine:
      network:
        interfaces:
        - interface: end0
          dhcp: true
    ```

    > **Note:** The configuration file for the patch file can change in each version. Check [the latest version of the talos configuration map](https://docs.siderolabs.com/talos/v1.14/reference/configuration/document-map) for values.

2) Use ``talsoctl`` to verify the hardware configuration of the nodes. Source the variables setup in the ``${CLUSTER_CONFIG_DIR}/cluster-config.env``file to use to interact with the nodes. Run the ``talosctl`` command with the arguments ``get disks`` to list the disks on a node, and the arguments ``get links`` to list the interfaces on the node. E.g.

    ```sh
    source ${CLUSTER_CONFIG_DIR}/cluster-config.env
    for nip in ${CLUSTER_NODES[@]}; do
      echo "Checking disks and links on ${nip}"
      talosctl get disks --insecure -n ${nip}
      talosctl get links --insecure -n ${nip}
    done
    ```

    > **NOTE:** verify the content(s) of the ``${CLUSTER_CONFIG_DIR}/control-plane-patch.yaml`` based on the output of the ``get disks``and ``get links``commands above. Only do this if any configuration needs to be done, e.g. Static IP, install disk, etc.

3) Generate the secrets bundle, this file contains the cryptographic keys, certificates, and tokens needed to secure the Talos Linux cluster.

    ```sh
    talosctl gen secrets -o ${CLUSTER_CONFIG_DIR}/generated/secrets.yaml
    ```

4) Generate the machine configuration files.

    ```sh
    talosctl gen config \
      ${CLUSTER_NAME} https://${CLUSTER_VIP}:6443 \
      --with-secrets               ${CLUSTER_CONFIG_DIR}/generated/secrets.yaml \
      --config-patch               @${CLUSTER_CONFIG_DIR}/search-domains-resolver-config.yaml \
      --config-patch               @${CLUSTER_CONFIG_DIR}/unattended-install-config.yaml \
      --config-patch-control-plane @${CLUSTER_CONFIG_DIR}/control-plane-patch.yaml \
      --config-patch-control-plane @${CLUSTER_CONFIG_DIR}/control-plane-allow-scheduling.yaml \
      --config-patch-worker        @${CLUSTER_CONFIG_DIR}/worker-patch.yaml \
      --dns-domain ${CLUSTER_DNS_DOMAIN} \
      --output ${CLUSTER_CONFIG_DIR}/generated \
      --additional-sans ${ADDITIONAL_SANS}
    ```

    > **Note:** After generating the configuration files, review the contents of the file to ensure they are correct. E.g. the install disk is specified correctly, scheduling is allowed on the control plane nodes, . If the content of the files are in-correct, make the necessary change(s) to the patch files and re-run the command with the ``--force`` flag.

5) After verifying the contents of the files, apply the configuration changes to the cluster based on the machine type. First set the ``TALOSCONFIG``variable to point to the generated ``talosconfig`` file.

    ```sh
    export TALOSCONFIG=$(find -L ${PWD} -type f -name "talosconfig")
    ```

    For control plane nodes use the below:

    ```sh
    for ip in "${CONTROL_PLANE_IPS[@]}"; do
      echo "=== Applying configuration to node $ip ==="
      talosctl apply-config --insecure \
        --nodes $ip \
        --file ${CLUSTER_CONFIG_DIR}/generated/controlplane.yaml \
        --config-patch @${CLUSTER_CONFIG_DIR}/hostname-config-${ip}.yaml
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
        --file ${CLUSTER_CONFIG_DIR}/generated/worker.yaml \
        --config-patch @${CLUSTER_CONFIG_DIR}/hostname-config-${ip}.yaml
      echo "Configuration applied to $ip"
      echo ""
    done
    ```

    If this is the first time starting up the nodes on the cluster execute the bootstrap command on the first node in the control plane ``talosctl bootstrap --nodes ${CONTROL_PLANE_IPS[0]} --endpoints ${CONTROL_PLANE_IPS[0]}``.

6) Add the cluster endpoint and nodes to the cluster config file. ``talosctl config endpoint ${CLUSTER_VIP}``, ``talosctl config node ${CONTROL_PLANE_IPS[@]} ${WORKER_IPS[@]}``

7) After applying the changes, wait for a few seconds and then check the status of the install ``talosctl health --nodes ${CLUSTER_VIP} --endpoints ${CLUSTER_VIP}``. ``talosctl dashboard``

### Allow scheduling on control plane nodes

Allow scheduling on the control plane nodes by disabling the taint in the ``KubeNodeConfig`` entry. Create a patch file to apply against the node:

```control-plane-allow-scheduling.yaml
apiVersion: v1alpha1
kind: KubeNodeConfig
taints:
  node-role.kubernetes.io/control-plane:
    $patch: delete
```

Apply the patch on all the control plane nodes:

```sh
for ip in "${CONTROL_PLANE_IPS[@]}"; do
  echo "=== Applying patch configuration to node $ip ==="
  talosctl patch mc --nodes $ip \
    --patch @./${CLUSTER_CONFIG_DIR}/control-plane-allow-scheduling.yaml
  echo "Configuration applied to $ip" && echo ""
done
```

### Add search domains for short name resolution

Create a patch file with the search domains entry.

```search-domains-resolver-config.yaml
apiVersion: v1alpha1
kind: ResolverConfig
searchDomains:
  domains:
    # look fo domains in the cluster first, then the local domain
    - xxx.xxx
    - xxx.xxx
  disableDefault: false # optional
```

Apply the configuration to each of the nodes

```sh
for ip in "${CLUSTER_NODES[@]}"; do
  echo "=== Applying patch configuration to node $ip ==="
  talosctl patch mc --nodes $ip \
    --patch @${CLUSTER_CONFIG_DIR}/search-domains-resolver-config.yaml
  echo "Configuration applied to $ip" && echo ""
done
```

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
talosctl -n ${CLUSTER_VIP} upgrade-k8s --to <version> --dry-run
```

## Longhorn storage configuration

Configuring longhorn storage is a multi-step process. It involves making the storage known to the OS, configuring Kubernetes for longhorn, installing longhorn in the Kubernetes cluster and then configuring longhorn to use the storage created in the preceding steps.

For our use case, we are going to install Longhorn v2 on the NVMe disks attached to the RK1 nodes. Longhorn is going to be configured across all our nodes (including the control-plane nodes).

### Making the disks known to Talos on each node

Begin by creating the ``RawVolumeConfig`` which will identify an unformatted partition on the disk and exposes it at a path for the OS (Talos). In our case, we are going to look for the ``nvme`` disks on the RK1 nodes. The below will identify the disks on the nodes configured in our cluster.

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
    # in our case, we specified the disk to use based on the dev path, however other CEL using the disk transport should also have worked.
    # match: disk.transport == 'nvme' && !system_disk
    match: disk.dev_path == "/dev/nvme0n1"
  minSize: 500GB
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

Identify the worker nodes that will provide storage to Longhorn, add one entry per worker node that will provide storage to Longhorn. *NOTE*, it is best to verify this step on a single node first while trailing the log for the same node. To delete the disk after configuration use ``talosctl wipe disk <disk> --drop-partition``. The value for ``${disk}`` would be the `ìd`` column

```sh
for ip in "${CLUSTER_NODES[@]}"; do
  echo "=== Applying longhorn configurations on node $ip ==="
  talosctl patch mc -n "${ip}" \
    --patch @${CLUSTER_CONFIG_DIR}/longhorn-raw-disk.yaml \
    --patch @${CLUSTER_CONFIG_DIR}/longhorn-v2-engine.yaml
done
```

*NOTE:* if you are getting an error in the logs while trying to initialize the disk volume, it might be necessary to wipe the disk partition. This can be done using the command ``talosctl wipe disk <disk> --drop-partition -n ${ip}``. This can occur when the disks were configured during the original machine setup. Or because the disks were used with longhorn v1 configurations. In my case, I had configured the disk during the initial machine configuration and could see errors related to *insufficient disk space* in the logs for the node. Wiping the disk from Talos then allowed me to reconfigure and use the disk. Since Longhorn v1.11, block disks that already contain a filesystem or partition table are rejected to prevent data loss. A RawVolumeConfig partition is unformatted, so it is accepted as-is, no wiping required.

```sh
for ip in "${CLUSTER_NODES[@]}"; do
  echo "=== Wiping disk on ip ${ip} ==="
  talosctl -n ${ip} wipe disk ${disk} --drop-partition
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

Then confirm the raw partition were provisioned (note the r- prefix on the volume name):

```sh
DISK_VOLUME_NAME=$(grep "^name:" `find -L ${PWD} -iname "longhorn-raw-disk.yaml"` | cut -d ':' -f2 | tr -d ' ')
for ip in "${CLUSTER_NODES[@]}"; do
  echo "=== Checking provisioned disks on ip ${ip} ==="
  talosctl get volumestatus r-${DISK_VOLUME_NAME} -n ${ip}
done
```

Once the disk are in a ``ready`` PHASE, we can continue to configuring privileged pod security on the cluster. Successful completion of the above completes the Talos configuration bits.

### Enabling privileged pod security in Kubernetes

Longhorn requires privileged containers to manage disks and mount volumes. Talos enables the Pod Security Admission Policies by default, which blocks the privileged containers. Create the longhorn-system namespace and label it to allow privileged workloads:

```sh
kubectl create namespace longhorn-system
kubectl label namespace longhorn-system pod-security.kubernetes.io/enforce=privileged
```

### Install Longhorn on the Kubernetes cluster

Add the Longhorn Helm repository and install Longhorn with the V2 Data Engine enabled. Setting ``createDefaultDiskLabeledNodes=true`` stops Longhorn from creating a default filesystem disk on every node, so the V2 engine schedules only onto the dedicated block device you register in the next step.

```sh
helm repo add longhorn https://charts.longhorn.io && \
helm repo update && \
helm install longhorn longhorn/longhorn \
  --namespace longhorn-system \
  --set defaultSettings.v1DataEngine=false \
  --set defaultSettings.v2DataEngine=true \
  --set defaultSettings.createDefaultDiskLabeledNodes=true \
  --set persistence.dataEngine=v2
```

Wait for the deployment to complete:

```sh
kubectl -n longhorn-system rollout status deploy/longhorn-driver-deployer && \
kubectl get pods -n longhorn-system
```

### Configure longhorn to see the block-type disk on each node

Enabling the V2 Data Engine does not automatically register the raw partition with Longhorn. The disk needs to be added to each Longhorn node as a block-type disk, pointing at the stable symlink created by Step 1.
​
Begin by adding the raw block device to each node, each Longhorn node resource is named after the Kubernetes node. For each storage node, set two things:

- a ``label``: ``(node.longhorn.io/create-default-disk=config)`` tells Longhorn to build its default disk from a custom configuration instead of auto-detecting one.
- an ``annotation``: ``(node.longhorn.io/default-disks-config)`` to point to the raw block device created in Step 1.

For each storage node (in our case both the control-plane and work nodes) we need to apply the label and configuration:

```sh
LONGHORN_WORKER_NODES=$(kubectl get nodes.longhorn.io -n longhorn-system -o jsonpath="{.items[*].metadata.name}")
for node in ${LONGHORN_WORKER_NODES[@]}; do
  echo "Adding block-type disk to Longhorn node: $node"
  kubectl label node "$node" \
    node.longhorn.io/create-default-disk="config"
  kubectl annotate node "$node" \
    node.longhorn.io/default-disks-config='[{"name":"longhorn-v2","path":"/dev/disk/by-partlabel/r-longhorn","diskType":"block","allowScheduling":true}]'
done
````

*NOTE:* If you wish to verify the path exists on the machine, you can run the command:

```sh
for ip in "${CLUSTER_NODES[@]}"; do
  echo "=== Checking disk partition on ip ${ip} ===";
  talosctl list -n ${ip} /dev/disk/by-partlabel/r-longhorn -l;
done
```

Verify that the disks were accepted and that the V2 instance-manager pods are running:

```sh
kubectl -n longhorn-system get pods -l longhorn.io/component=instance-manager
```

Check that the Longhorn nodes are registered:

```sh
kubectl get nodes.longhorn.io -n longhorn-system
```

You should see one entry per storage node, similar to:

```sh
NAME        READY   ALLOWSCHEDULING   SCHEDULABLE   AGE
xxxxxxxxx   True    true              True          2m
```

Each storage node should appear with ``SCHEDULABLE`` set to true. Inspect then nodes to confirm the block disk was accepted:

```sh
WORKER_NODES=$(kubectl get nodes -o jsonpath="{.items[*].metadata.name}")
for node in ${WORKER_NODES[@]}; do
  echo "Verifying block-type disk is associated to Longhorn node: $node"
  kubectl -n longhorn-system get nodes.longhorn.io ${node} \
    -o jsonpath="{.status.diskStatus['longhorn-v2'].conditions}" | jq -r
  echo ""
done
```

The disk’s Ready and Schedulable conditions should report status: "True". This can take a few seconds after the node is labeled and annotated, so wait a moment and re-run the command if you see status: "False".

### View longhorn dashboard

You can use port-forwarding to expose the longhorn frontend UI ``kubectl -n longhorn-system port-forward svc/longhorn-frontend 8080:80``.

### Miscellaneous

The ``talosctl read`` command can be used to view information about the physical node. E.g. ``talosctl read /proc/meminfo -n xxx.xxx.xxx.xx`` will print out the memory details about the specified node. Or similarly ``talosctl read /proc/cpuinfo -n xxx.xxx.xxx.xxx``.

View the details of the nodes using kubectl (including talos version) ``kubectl get nodes -o wide``.

To list the files in a directory ``talosctl list -n xxx.xxx.xxx.xxx /etc/``.  List files with details (size, permissions, timestamps) ``talosctl list -n xxx.xxx.xxx.xxx /etc/ -l``.  To list the files in a directory recursively ``talosctl list -n xxx.xxx.xxx.xxx /etc/ -r``.

``talosctl kubeconfig -n ${CLUSTER_VIP}``

## Acknowledgements

- [https://xphyr.net/post/kubernetes_using_turingpi_talos_and_rk1/](https://xphyr.net/post/kubernetes_using_turingpi_talos_and_rk1/)
- [https://docs.siderolabs.com/talos/v1.13/getting-started/getting-started](https://docs.siderolabs.com/talos/v1.13/getting-started/getting-started)
- [https://hackaday.com/2024/12/09/finally-putting-the-rk1-through-its-paces/](https://hackaday.com/2024/12/09/finally-putting-the-rk1-through-its-paces/)
- [https://piergorelli.com/blog/how-to-buld-a-desktop-kubernetescluster-with-turing-pi2-part-1/](https://piergorelli.com/blog/how-to-buld-a-desktop-kubernetescluster-with-turing-pi2-part-1/)
- [https://docs.siderolabs.com/kubernetes-guides/csi/longhorn#v2-data-engine](https://docs.siderolabs.com/kubernetes-guides/csi/longhorn#v2-data-engine)
- [https://oneuptime.com/blog/post/2026-03-03-access-files-on-a-talos-linux-node-no-ssh-shell/view](https://oneuptime.com/blog/post/2026-03-03-access-files-on-a-talos-linux-node-no-ssh-shell/view)
