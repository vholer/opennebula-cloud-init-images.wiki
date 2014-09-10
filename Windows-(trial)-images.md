# Requirements

Get

* Windows ISO, evaluation versions:
 * [Windows 7 SP1 Professional](http://www.softpedia.com/get/System/OS-Enhancements/Windows-7.shtml)
 * [Windows 8.1 Enterprise](http://www.microsoft.com/en-us/evalcenter/evaluate-windows-8-1-enterprise)
* latest Windows [VirtIO drivers](http://alt.fedoraproject.org/pub/alt/virtio-win/latest/images/bin/)
* local QEMU/KVM and `qemu-img` tool

# Steps

Create empty image. Run installer, load all VirtIO drivers, let installer copy all data into image and during first machine reboot stop virtual machine and deploy this image with partially installed Windows into cloud.

#### Create image

Create empty QCOW2 image:

```bash
$ qemu-img create -o cluster_size=2M -f qcow2 hd.qcow2 64G
```

#### Install

Run installer:

```bash
$ qemu-system-x86_64 -machine accel=kvm -m 4096 \
    -no-reboot -vga std \
    -drive file=hd.qcow2,if=virtio \
    -drive file=windows.iso,if=ide,media=cdrom \
    -drive file=virtio-win-0.1-81.iso,if=ide,media=cdrom \
    -net nic,model=virtio -net user
```

Choose your locales, e.g.:

* *Language to install*: English
* *Time and currency format*: Czech (Czech Republic)
* *Keyboard or input method*: US

In target disk/partition dialog choose to load (VirtIO) drivers from
CD-ROM, **UNHIDE** uncompatible drivers and choose **all** to install.

[[images/w8.png]]

When drivers are installed, choose the hard-disk and continue with first
installation phase where all files are transfered from CD-ROM to target disk.
Virtual machine is then shut down and Windows image is nearly ready.

Installation will be finished on each cloud image instantiation, takes
just few minutes. This ensures a trial period begins when each virtual
machine starts for the first time and not when image was created.

#### Compress image

```bash
$ qemu-img convert -c -O qcow2 hd.qcow2 chd.qcow2
```