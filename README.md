# Encrypted LVM Debian 13 from scratch with debootstrap in VirtualBox

A step-by-step guide to building a minimal Debian 13 (trixie) server by hand: LUKS encryption, LVM inside it, an unencrypted `/boot`, GRUB on a BIOS/MBR disk, SSH on port 4242 and a sudo user. We skip the Debian installer on purpose. Doing it manually takes longer, and it is the only way to have a real answer when someone asks what each piece does.

Tested with: VirtualBox 7.0 on an x86_64 host, Debian 13 (trixie), BIOS/MBR (EFI off). UTM and ARM hosts are out of scope.

Before you start, check on the [Debian releases page](https://www.debian.org/releases/) that trixie is still the latest stable release. If it is not, codenames and package names below may need updating.

## Contents

1. [Before you start](#1-before-you-start)
   - [How this guide works](#how-this-guide-works)
   - [Pick a layout](#pick-a-layout)
   - [What we are building](#what-we-are-building)
   - [Variables used in this guide](#variables-used-in-this-guide)
2. [Download the ISO and create the VM](#2-download-the-iso-and-create-the-vm)
   - [2.1 Download the live ISO](#21-download-the-live-iso)
   - [2.2 Create the VM](#22-create-the-vm)
3. [Boot the live ISO and get SSH](#3-boot-the-live-iso-and-get-ssh)
   - [3.1 Boot the live ISO](#31-boot-the-live-iso)
   - [3.2 Install SSH](#32-install-ssh)
   - [3.3 Connect from your host terminal](#33-connect-from-your-host-terminal)
   - [3.4 Become root](#34-become-root)
4. [Partition, encrypt and mount](#4-partition-encrypt-and-mount)
   - [4.0 Set the variables](#40-set-the-variables)
   - [4.1 Look at the disk](#41-look-at-the-disk)
   - [4.2 Partition the disk with fdisk](#42-partition-the-disk-with-fdisk)
   - [4.3 Install the tools](#43-install-the-tools)
   - [4.4 Create and open the LUKS container](#44-create-and-open-the-luks-container)
   - [4.5 Create the volume group and the logical volumes](#45-create-the-volume-group-and-the-logical-volumes)
   - [4.6 Create the filesystems and swap](#46-create-the-filesystems-and-swap)
   - [4.7 Mount everything](#47-mount-everything)
5. [Install the base system](#5-install-the-base-system)
   - [5.1 Run debootstrap](#51-run-debootstrap)
   - [5.2 Generate the fstab](#52-generate-the-fstab)
6. [Configure the system in the chroot](#6-configure-the-system-in-the-chroot)
   - [6.1 Enter the chroot](#61-enter-the-chroot)
   - [6.2 Set the variables and the red prompt](#62-set-the-variables-and-the-red-prompt)
   - [6.3 Locale](#63-locale)
   - [6.4 Timezone](#64-timezone)
   - [6.5 Hostname](#65-hostname)
   - [6.6 Disk unlock configuration](#66-disk-unlock-configuration)
   - [6.7 SSH on port 4242](#67-ssh-on-port-4242)
   - [6.8 Users and passwords](#68-users-and-passwords)
   - [6.9 sudo](#69-sudo)
   - [6.10 Kernel and bootloader](#610-kernel-and-bootloader)
   - [6.11 Network](#611-network)
   - [6.12 Leave the chroot](#612-leave-the-chroot)
7. [Tear down and detach the ISO](#7-tear-down-and-detach-the-iso)
   - [7.1 Give the installed system a DNS server](#71-give-the-installed-system-a-dns-server)
   - [7.2 Unmount and close, in this order](#72-unmount-and-close-in-this-order)
   - [7.3 Detach the ISO](#73-detach-the-iso)
8. [First boot](#8-first-boot)
   - [8.1 Start the VM and unlock the disk](#81-start-the-vm-and-unlock-the-disk)
   - [8.2 Check the system](#82-check-the-system)
   - [8.3 Reach it by SSH from your host](#83-reach-it-by-ssh-from-your-host)
   - [8.4 Compare with the subject's lsblk](#84-compare-with-the-subjects-lsblk)
9. [Signature and clone](#9-signature-and-clone)
10. [Recovery: if something breaks](#10-recovery-if-something-breaks)
11. [What's next](#11-whats-next)

## 1. Before you start

### How this guide works

- Every phase starts with a small variables block. Variables vanish when you open a new shell, enter the chroot or reconnect over SSH, so re-paste the block whenever that happens.
- A banner such as "📍 Live ISO, as root" tells you where a step runs.

### Pick a layout

You build one of two layouts. Pick now, because it decides a few lines in [section 4](#4-partition-encrypt-and-mount).

| | Mandatory layout | Bonus layout |
|---|---|---|
| `/boot` | `sda1`, 256 MB, not encrypted | same |
| Inside LVM | `root`, `swap`, `home` | `root`, `swap`, `home`, `var`, `var-log`, `srv`, `tmp` |

Both layouts use the same 4 GB VM disk. Everything except two things is identical for both: the sizes table and the `lvcreate` block. You also set one ordered variable, `LVS`, which lists each logical volume with its mount point. The `mkfs`, mount and fstab steps loop over it, so those blocks are the same on both paths.

### What we are building

The disk stack, from the virtual disk up to the logical volumes:

```mermaid
flowchart TD
    D["/dev/sda: virtual disk, MBR partition table"]
    D --> P1["sda1: primary, 256 MB, ext4, mounted on /boot (not encrypted)"]
    D --> P2["sda2: extended partition (only a container)"]
    P2 --> P5["sda5: logical partition, all the remaining space"]
    P5 --> LUKS["LUKS container, opened as /dev/mapper/sda5_crypt"]
    LUKS --> VG["LVM volume group LVMGroup"]
    VG --> LV1["root: /"]
    VG --> LV2["swap"]
    VG --> LV3["home: /home"]
    VG --> LV4["bonus layout only: var, var-log, srv, tmp"]
```

And the chain of events at boot, which is the reason the order of some steps below matters:

```mermaid
flowchart LR
    A["BIOS reads the MBR"] --> B["GRUB (core image in the gap before sda1)"]
    B --> C["GRUB reads /boot on sda1: grub.cfg, kernel, initramfs"]
    C --> D["Kernel starts with the initramfs in RAM"]
    D --> E["initramfs asks for the passphrase and opens sda5_crypt, as listed in crypttab"]
    E --> F["LVM activates LVMGroup"]
    F --> G["Root is mounted and systemd takes over"]
```

### Variables used in this guide

| Variable | Meaning | Default | Set in |
|---|---|---|---|
| `VG` | LVM volume group name | `LVMGroup` | [section 4](#4-partition-encrypt-and-mount) |
| `LVS` | ordered list of `name:mountpoint` for every logical volume that gets a filesystem | depends on layout | [section 4](#4-partition-encrypt-and-mount) |
| `LOGIN` | your username; the hostname is `LOGIN` followed by `42` | `jdoe` | [section 6](#6-configure-the-system-in-the-chroot) |
| `CODENAME` | Debian release name, read from the live ISO | `trixie` | [section 5](#5-install-the-base-system) |
| `TIMEZONE` | a name from the tz database | `Africa/Casablanca` | [section 6](#6-configure-the-system-in-the-chroot) |
| `VM` | VM name, used by every `VBoxManage` call (host side) | `born2beroot` | [section 2](#2-download-the-iso-and-create-the-vm) |
| `ISO` | absolute path of the live ISO (host side) | the downloaded file | [section 2](#2-download-the-iso-and-create-the-vm) |
| `DISK` | path of the VM's `.vdi` (host side) | `$HOME/VirtualBox VMs/$VM/$VM.vdi` | [section 2](#2-download-the-iso-and-create-the-vm) |

## 2. Download the ISO and create the VM

**📍 Host terminal**

### 2.1 Download the live ISO

```bash
mkdir -p "$HOME/goinfre"
URL=https://cdimage.debian.org/debian-cd/current-live/amd64/iso-hybrid
ISO=$(curl -sL "$URL/" | grep -o 'debian-live-[0-9.]\+-amd64-standard\.iso' | head -1)
wget -N -P "$HOME/goinfre" "$URL/$ISO"
ISO=$HOME/goinfre/$ISO
```

This fetches the current standard live image (text only, around 2 GB). `mkdir -p` creates `~/goinfre` if it does not exist and does nothing if it does. `-P` tells `wget` to save the file into that directory, whatever your current directory is, and `-N` skips the download if you already have an up-to-date copy there. `ISO` ends up as the absolute path of the file in `~/goinfre`, which is what the `VBoxManage` call in [2.2](#22-create-the-vm) needs.

### 2.2 Create the VM

```bash
VM=born2beroot
DISK="$HOME/VirtualBox VMs/$VM/$VM.vdi"
VBoxManage createvm --name "$VM" --ostype Debian_64 --default --register &&
VBoxManage modifyvm "$VM" --memory 1024 &&
VBoxManage modifyvm "$VM" --natpf1 "live-ssh,tcp,127.0.0.1,2222,,22" &&
VBoxManage modifyvm "$VM" --natpf1 "installed-ssh,tcp,127.0.0.1,2223,,4242" &&
VBoxManage createmedium disk --filename "$DISK" --size 4096 &&
VBoxManage storageattach "$VM" --storagectl SATA --port 0 --device 0 --type hdd --medium "$DISK" &&
VBoxManage storageattach "$VM" --storagectl SATA --port 1 --device 0 --type dvddrive --medium "$ISO"
```

The `&&` chain stops at the first failure. If `createvm` complains, the name is already taken by an older VM: remove it (`VBoxManage unregistervm "$VM" --delete`) or change `VM`. The disk is a sparse 4 GB `.vdi`, so it only takes real space on your host as the guest writes to it.

The two NAT rules forward host port 2222 to the live system's SSH (22) and host port 2223 to the installed system's (4242). The ports differ because the two systems are different machines with different SSH host keys, and separate host ports keep your `known_hosts` file quiet. `127.0.0.1` keeps the forwards private to your machine.

## 3. Boot the live ISO and get SSH

You type into the VirtualBox window only in [3.2](#32-install-ssh) and at the disk passphrase prompt in [8.1](#81-start-the-vm-and-unlock-the-disk). Everything else runs over SSH.

### 3.1 Boot the live ISO

**📍 Host terminal**

```bash
VBoxManage startvm "$VM"
```

Pick the first entry in the boot menu.

### 3.2 Install SSH

**📍 Live ISO console (the VirtualBox window)**

```bash
sudo apt install -y openssh-server
```

### 3.3 Connect from your host terminal

**📍 Host terminal**

```bash
ssh -p 2222 user@localhost
```

The live image's default account is `user` with password `live`.

<details>
<summary>Troubleshooting: "REMOTE HOST IDENTIFICATION HAS CHANGED"</summary>

Every boot of the live ISO is a brand new machine with brand new SSH host keys, so your host remembers a key that no longer matches and `ssh` refuses to connect. Connect with these options instead:

```bash
ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -p 2222 user@localhost
```

The two `-o` options make SSH skip the host key check and keep it out of your `known_hosts` file. That is safe here because the connection never leaves your machine, but do not use these options for real remote servers.

</details>

### 3.4 Become root

**📍 Live ISO, as root**

```bash
sudo -i
```

## 4. Partition, encrypt and mount

**📍 Live ISO, as root**

### 4.0 Set the variables

Paste the block for your layout. Only one of the two.

Mandatory layout:

```bash
VG=LVMGroup
LVS=(root:/ home:/home)
```

Bonus layout:

```bash
VG=LVMGroup
LVS=(root:/ home:/home var:/var var-log:/var/log srv:/srv tmp:/tmp)
```

`LVS` is read in order. `root` comes first because everything else is mounted under it, and in the bonus layout `var` comes before `var-log` for a reason you will meet in [4.7](#47-mount-everything). Swap is not in the list because it is not mounted anywhere.

### 4.1 Look at the disk

```bash
lsblk
```

The live image shows a few loop devices and `sr0` (the ISO). Ignore them. You want to see `sda` at your chosen size with no partitions under it.

### 4.2 Partition the disk with fdisk

```bash
printf '%s\n' o n '' '' '' +256M n e '' '' '' n '' '' w | fdisk /dev/sda
```

Each argument is one answer to an fdisk prompt, and `''` is Enter, the default.

This creates `sda1` (primary, 256 MB, for `/boot`), `sda2` (extended, all the rest) and `sda5` (logical, inside `sda2`, for LUKS). The first sector stays at the default 2048, which leaves the gap GRUB needs before `sda1`. Check the result:

```bash
fdisk -l /dev/sda
```

<details>
<summary>Expected partition table (4 GB disk)</summary>

```text
Device     Boot  Start     End Sectors  Size Id Type
/dev/sda1         2048  526335  524288  256M 83 Linux
/dev/sda2       526336 8388607 7862272  3.7G  5 Extended
/dev/sda5       528384 8388607 7860224  3.7G 83 Linux
```

Sizes and sector numbers shift a little with your disk, the structure does not.

</details>

### 4.3 Install the tools

```bash
apt install -y cryptsetup debootstrap arch-install-scripts
```

`arch-install-scripts` provides `genfstab` and `arch-chroot`.

### 4.4 Create and open the LUKS container

```bash
cryptsetup luksFormat --label cryptroot /dev/sda5
```

cryptsetup asks you to confirm by typing `YES` in capitals, then asks for the passphrase twice. The label `cryptroot` is how `/etc/crypttab` will find this partition later, so keep it exactly as written.

> [!WARNING]
> Write the passphrase down somewhere safe before you continue. You need it to unlock the disk at every boot, and your evaluator will need it at the defense. If you forget it, the data is gone for good: there is no recovery, and the only option is to start over from [section 4](#4-partition-encrypt-and-mount).

```bash
cryptsetup open /dev/sda5 sda5_crypt
```

This asks for the passphrase and creates `/dev/mapper/sda5_crypt`, the decrypted view of the partition.

### 4.5 Create the volume group and the logical volumes

```bash
vgcreate "$VG" /dev/mapper/sda5_crypt
```

vgcreate turns the decrypted device into an LVM physical volume on the way. Now carve it up. Sizes:

| Logical volume | Mandatory layout | Bonus layout | Mounted on |
|---|---|---|---|
| `swap` | 256M | 256M | swap |
| `home` | 256M | 256M | `/home` |
| `var` | not created | 1G | `/var` |
| `srv` | not created | 128M | `/srv` |
| `tmp` | not created | 256M | `/tmp` |
| `var-log` | not created | 256M | `/var/log` |
| `root` | all remaining space | all remaining space | `/` |

These sizes are small on purpose, to keep the VM light. `root` takes whatever is left, so a bigger disk simply means a bigger root.

Mandatory layout:

```bash
lvcreate -L 256M -n swap "$VG"
lvcreate -L 256M -n home "$VG"
lvcreate -l 100%FREE -n root "$VG"
```

Bonus layout:

```bash
lvcreate -L 256M -n swap "$VG"
lvcreate -L 256M -n home "$VG"
lvcreate -L 1G -n var "$VG"
lvcreate -L 128M -n srv "$VG"
lvcreate -L 256M -n tmp "$VG"
lvcreate -L 256M -n var-log "$VG"
lvcreate -l 100%FREE -n root "$VG"
```

`root` goes last on purpose: `100%FREE` means whatever remains after the others.

### 4.6 Create the filesystems and swap

```bash
mkfs.ext4 /dev/sda1
for entry in "${LVS[@]}"; do
  mkfs.ext4 "/dev/$VG/${entry%%:*}"
done
```

`${entry%%:*}` strips everything from the first colon on, leaving the volume name. Now swap:

```bash
mkswap "/dev/$VG/swap"
swapon "/dev/$VG/swap"
```

Turning swap on now is not just tidiness. `genfstab` in [section 5](#5-install-the-base-system) reports what is active, and it needs to see swap.

### 4.7 Mount everything

```bash
for entry in "${LVS[@]}"; do
  lv=${entry%%:*}
  mp=${entry#*:}
  mkdir -p "/mnt$mp"
  mount "/dev/$VG/$lv" "/mnt$mp"
done
mkdir -p /mnt/boot
mount /dev/sda1 /mnt/boot
[ -d /mnt/tmp ] && chmod 1777 /mnt/tmp
```

Order matters here. Root has to be mounted first, and in the bonus layout `/var` has to be mounted before `/var/log`. Mount them the other way round and `/var` covers your log volume, which then sits there unreachable and quietly empty. The `LVS` order already takes care of it.

The last line sets the sticky bit on `/tmp` if you have a separate one. On the mandatory layout there is no `/mnt/tmp` yet and the line does nothing.

<details>
<summary>🛡️ Understand it: why /boot is not encrypted</summary>

GRUB and the BIOS have to read the kernel and the initramfs before anything can ask for a passphrase, so those files must sit somewhere GRUB can read without help. Encrypting `/boot` as well is possible with GRUB but needs a different setup and is easy to get wrong. The cost of leaving it open is that someone with physical access could tamper with the kernel or the initramfs. The data stays unreadable, and for this project that is the accepted trade-off. `/boot` also sits outside LVM, which is the usual recommendation for a GRUB setup with LVM root.

</details>

Check with `lsblk`: every logical volume should be mounted under `/mnt`, and swap should show as `[SWAP]`.

## 5. Install the base system

**📍 Live ISO, as root**

### 5.1 Run debootstrap

```bash
CODENAME=$(. /etc/os-release && echo "$VERSION_CODENAME")
debootstrap --variant=minbase "$CODENAME" /mnt http://deb.debian.org/debian
```

The first line reads the release name (`trixie`) from the live system itself, so the installed system always matches the ISO you booted. The `. /etc/os-release` runs inside `$(...)` so its other variables do not leak into your shell. `debootstrap` then downloads and unpacks a minimal Debian into `/mnt`, which is your new root filesystem. It takes a few minutes depending on your connection. If it fails or gets interrupted, see [section 10](#10-recovery-if-something-breaks).

<details>
<summary>Expected last line</summary>

```text
I: Base system installed successfully.
```

</details>

### 5.2 Generate the fstab

```bash
genfstab -U /mnt > /mnt/etc/fstab
```

`genfstab` writes one UUID-based line per mounted filesystem plus the active swap. Check with `cat /mnt/etc/fstab`.

## 6. Configure the system in the chroot

### 6.1 Enter the chroot

**📍 Live ISO, as root**

```bash
arch-chroot /mnt
```

`arch-chroot` is plain `chroot` plus the `/proc`, `/sys` and `/dev` mounts.

### 6.2 Set the variables and the red prompt

**📍 Inside the chroot**

```bash
LOGIN=jdoe
TIMEZONE=Africa/Casablanca
export DEBIAN_FRONTEND=noninteractive
PS1='\[\e[01;31m\]chroot@\h\[\e[00m\]:\[\e[01;34m\]\w\[\e[00m\]\$ '
```

Replace `jdoe` with your own login if it differs. `DEBIAN_FRONTEND=noninteractive` stops package installs from opening dialog screens. The `PS1` line makes the prompt red and starts it with `chroot@`, so you can always tell this shell from the live one.

### 6.3 Locale

**📍 Inside the chroot**

```bash
apt -y install locales
```

```bash
sed -i 's/^# \(en_US.UTF-8 UTF-8\)/\1/' /etc/locale.gen
locale-gen
```

The `sed` command removes the leading `# ` from the `en_US.UTF-8 UTF-8` line in `/etc/locale.gen`, and `locale-gen` then builds that locale.

### 6.4 Timezone

```bash
ln -sf "/usr/share/zoneinfo/$TIMEZONE" /etc/localtime
```

### 6.5 Hostname

```bash
echo "${LOGIN}42" > /etc/hostname
```

The subject wants your login followed by `42`. Now the hosts file:

```bash
cat > /etc/hosts <<EOF
127.0.0.1 localhost
127.0.1.1 ${LOGIN}42
EOF
```

This heredoc delimiter is not quoted, unlike the later ones, on purpose: it lets the shell fill in `${LOGIN}`.

### 6.6 Disk unlock configuration

**📍 Inside the chroot**

This step has to happen before the kernel goes in. The kernel's initramfs is generated at install time, and it only knows about your encrypted disk if `crypttab` is already there.

```bash
apt -y install cryptsetup-initramfs lvm2
```

```bash
echo "sda5_crypt LABEL=cryptroot none luks,initramfs" > /etc/crypttab
```

<details>
<summary>🛡️ Understand it: initramfs and crypttab</summary>

At boot the kernel has to mount a root filesystem that sits inside an encrypted container, and it cannot do that alone. So GRUB loads a small filesystem image, the initramfs, into RAM next to the kernel. It carries `cryptsetup` and the LVM tools, asks for your passphrase, opens the container and activates the volume group, and only then does the real root get mounted.

`/etc/crypttab` tells the initramfs what to unlock. The line has four fields: the mapping name (`sda5_crypt`), the device to find (`LABEL=cryptroot`, the label we set when formatting), a key file (`none` means ask for a passphrase) and options (`luks` for the format, `initramfs` to include it in the early boot image). Debian builds the image with initramfs-tools and the `cryptsetup-initramfs` package, where Arch uses mkinitcpio hooks.

</details>

### 6.7 SSH on port 4242

```bash
apt -y install openssh-server
```

```bash
cat > /etc/ssh/sshd_config.d/42.conf <<'EOF'
Port 4242
PermitRootLogin no
EOF
systemctl enable ssh
```

The subject requires port 4242 and no SSH login as root. The drop-in file in `sshd_config.d` overrides the defaults without touching the main config.

### 6.8 Users and passwords

```bash
groupadd user42
useradd -m -s /bin/bash -G sudo,user42 "$LOGIN"
```

> [!TIP]
> Do not spend time on these two passwords. Pick something short and simple (letters and digits are enough), because you will replace both of them once the password policy is in place. This is about the `root` and user passwords only: the LUKS passphrase from [4.4](#44-create-and-open-the-luks-container) is a different thing, so keep that one safe.

Now set the passwords. Each command prompts twice:

```bash
passwd root
```

```bash
passwd "$LOGIN"
```

These are placeholders until the password policy is in place (see [section 11](#11-whats-next)).

### 6.9 sudo

```bash
apt -y install sudo
```

Your user is already in the `sudo` group, which is enough for sudo to work. Hardening its rules comes later.

### 6.10 Kernel and bootloader

```bash
apt -y install grub-pc
apt -y install linux-image-amd64
```

Installing the kernel generates the initramfs using the `crypttab` from [6.6](#66-disk-unlock-configuration), and it also brings AppArmor along, which the subject wants running at boot. Then install GRUB to the disk and generate its config:

```bash
grub-install --target=i386-pc /dev/sda
update-grub
```

Do not skip `update-grub`. It writes the config GRUB reads at boot and makes GRUB aware of the new kernel and initramfs.

<details>
<summary>🛡️ Understand it: GRUB</summary>

On a BIOS/MBR disk, `grub-install` puts GRUB's core image in the gap before the first partition, the space our 2048-sector offset left free. At boot the BIOS runs that image, which finds `/boot` on `sda1` and reads `grub.cfg` from there. The config lists the kernel and initramfs to load. `update-grub` regenerates `grub.cfg` from what is installed in `/boot`.

</details>

### 6.11 Network

```bash
[ -d /etc/systemd/network ] || mkdir /etc/systemd/network
```

```bash
cat > /etc/systemd/network/20-wired.network <<'EOF'
[Match]
Name=en*

[Network]
DHCP=yes
EOF
systemctl enable systemd-networkd
```

systemd-networkd will request an address by DHCP on any wired interface whose name starts with `en`, which covers the NIC VirtualBox gives you. VirtualBox's NAT hands out 10.0.2.15.

### 6.12 Leave the chroot

```bash
exit
```

The red prompt disappears and you are back in the live shell.

## 7. Tear down and detach the ISO

**📍 Live ISO, as root**

Variables for this phase:

```bash
VG=LVMGroup
```

### 7.1 Give the installed system a DNS server

```bash
echo "nameserver 10.0.2.3" > /mnt/etc/resolv.conf
```

The installed system has no resolver configured, so we hand it VirtualBox's built-in DNS server for NAT networks. This goes after leaving the chroot because while you are inside, `arch-chroot` puts the live system's resolver file over the target's, so the real file is only reachable from outside.

### 7.2 Unmount and close, in this order

```bash
umount -R /mnt
swapoff "/dev/$VG/swap"
vgchange -an "$VG"
cryptsetup close sda5_crypt
poweroff
```

Each command undoes one layer of [section 4](#4-partition-encrypt-and-mount) from the top down: filesystems, swap, volume group, LUKS. Skip a layer and the next one complains that the device is busy. `poweroff` ends your SSH session and shuts the VM down.

### 7.3 Detach the ISO

**📍 Host terminal**

```bash
VM=born2beroot
VBoxManage storageattach "$VM" --storagectl SATA --port 1 --device 0 --type dvddrive --medium none
```

If the ISO stays attached, the VM may boot into the live system again instead of your install.

## 8. First boot

### 8.1 Start the VM and unlock the disk

**📍 Host terminal, then the VirtualBox window**

```bash
VM=born2beroot
VBoxManage startvm "$VM"
```

The VM window shows a passphrase prompt:

```text
Please unlock disk sda5_crypt:
```

Type the LUKS passphrase, then log in as your user with the password you set in [6.8](#68-users-and-passwords).

<details>
<summary>Troubleshooting: the unlock prompt never appears or the VM boots the live ISO</summary>

If you land in the live system again, the ISO is still attached: power the VM off and repeat [7.3](#73-detach-the-iso). If GRUB or the initramfs complains instead, the cause is almost always `crypttab` being wrong or missing when the kernel was installed. Follow the recipe in [section 10](#10-recovery-if-something-breaks).

</details>

### 8.2 Check the system

**📍 Installed system, as your user**

```bash
hostname
id
head -n 2 /etc/os-release
```

<details>
<summary>Expected output</summary>

```text
jdoe42
uid=1000(jdoe) gid=1001(jdoe) groups=1001(jdoe),27(sudo),1000(user42)
PRETTY_NAME="Debian GNU/Linux 13 (trixie)"
NAME="Debian GNU/Linux"
```

</details>

Check that sudo works and AppArmor is loaded:

```bash
sudo whoami
sudo /usr/sbin/aa-status
```

`whoami` should print `root`, and the first line of `aa-status` should say that the apparmor module is loaded.

### 8.3 Reach it by SSH from your host

**📍 Host terminal**

```bash
ssh -p 2223 jdoe@localhost
```

Use your own login if it is not `jdoe`. Accept the fingerprint, enter your user's password and you are in on port 4242 through the forward. Now confirm that root cannot log in over SSH:

```bash
ssh -p 2223 root@localhost
```

<details>
<summary>Expected output</summary>

```text
root@localhost's password:
Permission denied, please try again.
```

</details>

### 8.4 Compare with the subject's lsblk

**📍 Installed system, as your user**

```bash
lsblk
```

Compare yours with the block for your layout. Disk sizes and the exact numbers will differ a little, and the minor numbers and the order of the logical volumes can differ too. Names, types and mount points should match, and they should match the structure of the examples in the subject.

<details>
<summary>Expected lsblk, mandatory layout (4 GB disk)</summary>

```text
NAME                MAJ:MIN RM  SIZE RO TYPE  MOUNTPOINTS
sda                   8:0    0    4G  0 disk
├─sda1                8:1    0  256M  0 part  /boot
├─sda2                8:2    0    1K  0 part
└─sda5                8:5    0  3.7G  0 part
  └─sda5_crypt      254:0    0  3.7G  0 crypt
    ├─LVMGroup-swap 254:1    0  256M  0 lvm   [SWAP]
    ├─LVMGroup-home 254:2    0  256M  0 lvm   /home
    └─LVMGroup-root 254:3    0  3.2G  0 lvm   /
```

</details>

<details>
<summary>Expected lsblk, bonus layout (4 GB disk)</summary>

```text
NAME                   MAJ:MIN RM  SIZE RO TYPE  MOUNTPOINTS
sda                      8:0    0    4G  0 disk
├─sda1                   8:1    0  256M  0 part  /boot
├─sda2                   8:2    0    1K  0 part
└─sda5                   8:5    0  3.7G  0 part
  └─sda5_crypt         254:0    0  3.7G  0 crypt
    ├─LVMGroup-swap    254:1    0  256M  0 lvm   [SWAP]
    ├─LVMGroup-home    254:2    0  256M  0 lvm   /home
    ├─LVMGroup-var     254:3    0    1G  0 lvm   /var
    ├─LVMGroup-srv     254:4    0  128M  0 lvm   /srv
    ├─LVMGroup-tmp     254:5    0  256M  0 lvm   /tmp
    ├─LVMGroup-var--log 254:6    0  256M  0 lvm   /var/log
    └─LVMGroup-root    254:7    0  1.6G  0 lvm   /
```

`var--log` has two dashes because LVM doubles the dash in the name when it builds the device-mapper name. The subject's example shows the same.

</details>

## 9. Signature and clone

Your submission includes a `signature.txt` with the SHA-1 hash of the VM's `.vdi` disk file. The hash is compared with your VM at the defense.

> [!CAUTION]
> Hash the `.vdi` only with the VM powered off, and never boot the original VM after that. Any boot writes to the disk, the hash changes, and a signature that does not match gives grade 0.
>
> The evaluator must work on a clone, and never on a linked one. According to the [VirtualBox manual](https://docs.oracle.com/en/virtualization/virtualbox/7.0/user/Introduction.html#clone), a linked clone made from the current state of a VM creates a new snapshot, and a detected snapshot gives grade 0. Tell your evaluator this before they start.

**📍 Host terminal**

```bash
VM=born2beroot
DISK="$HOME/VirtualBox VMs/$VM/$VM.vdi"
sha1sum "$DISK"
```

Paste the result into `signature.txt`. Then create the clone the evaluator will use. Plain `clonevm` makes a full clone of the current state, so do not add `--options link`:

```bash
VBoxManage clonevm "$VM" --name "${VM}-eval" --register
```

Neither VM may have a snapshot. `VBoxManage snapshot "$VM" list` should list none.

## 10. Recovery: if something breaks

<details>
<summary>If something breaks</summary>

### Re-enter the chroot from a fresh live ISO

1. If the ISO is detached, attach it again with the last `storageattach` line from [2.2](#22-create-the-vm) (re-paste `VM` and `ISO` first). Then redo [3.1](#31-boot-the-live-iso) to [3.4](#34-become-root): a fresh live system has forgotten `openssh-server`.
2. Repeat the apt line from [4.3](#43-install-the-tools).
3. Paste the variables block for your layout from [4.0](#40-set-the-variables).
4. Open the LUKS container and activate the volume group (you type the passphrase):

```bash
cryptsetup open /dev/sda5 sda5_crypt
vgchange -ay "$VG"
```

5. Run the mount block from [4.7](#47-mount-everything) again. It is safe on a disk that already has everything on it. The order is the same: root first, `/var` before `/var/log`.
6. Enter the chroot and re-paste the block from [6.2](#62-set-the-variables-and-the-red-prompt):

```bash
arch-chroot /mnt
```

### debootstrap died halfway

Unmount everything, then redo the filesystems from [4.6](#46-create-the-filesystems-and-swap) (mkfs asks for confirmation on volumes that already hold a filesystem, answer `y`), mount again with [4.7](#47-mount-everything) and rerun [5.1](#51-run-debootstrap).

```bash
umount -R /mnt
```

### You typed the wrong passphrase or cannot unlock at boot

At the `cryptsetup open` prompt a wrong passphrase just prints an error. Run the command again. If the installed system will not unlock at boot, re-enter the chroot with the recipe above, check that `/etc/crypttab` contains the line from [6.6](#66-disk-unlock-configuration) and rebuild the initramfs:

```bash
update-initramfs -u
```

</details>

## 11. What's next

> [!IMPORTANT]
> The subject requires you to change all passwords on the machine once the password policy is in place, root included. The ones you set in [6.8](#68-users-and-passwords) are placeholders.

The minimal system ships without `man`. Install it with `sudo apt install man-db` when you need the manuals.
