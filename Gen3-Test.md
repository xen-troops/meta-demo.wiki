Get yocto setup as described here: http://elinux.org/R-Car/Boards/Yocto-Gen3 until steps to source source poky/oe-init-build-env (finish at step 6).

    cd $WORK
    git clone git://git.yoctoproject.org/meta-selinux -b jethro
    git clone git://git.yoctoproject.org/meta-virtualization -b krogoth
    git clone https://github.com/xen-troops/meta-demo.git -b gen3-test
    . ./poky/oe-init-build-env build-m3ulcb
    cp ../meta-demo/meta-rcar-gen3-xen/doc/bblayers.conf conf/bblayers.conf
    cp ../meta-demo/meta-rcar-gen3-xen/doc/local-wayland.conf conf/local.conf
    bitbake core-image-weston

After all is built go to the NFS root folder, from it:

    sudo mkdir dom0
    cd dom0
    sudo tar -xf $WORK/build-m3ulcb/tmp/deploy/images/m3ulcb-domx/core-image-weston-m3ulcb-domx.tar.bz2
    cd -
    sudo mkdir domu
    cd domu
    sudo tar -xf $WORK/build-m3ulcb/tmp/deploy/images/m3ulcb-domx/core-image-weston-m3ulcb-domx.tar.bz2

Export both folders through NFS: dom0 for 192.168.1.10, domu for 192.168.1.10. Unless you changed dom0 and domu IP addresses.

Setup board to be boot from tftp as explained here: https://github.com/xen-troops/manifests/wiki/TFTP-boot

The board MUST be flashed with an ATF build by this yocto, because it is configured to jump to u-boot in EL2 what is required by hypervisor.

After preparations boot the board. 
