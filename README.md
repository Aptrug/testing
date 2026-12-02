# Born2beRoot without the Debian GUI installer (the Arch way™)

Build an encrypted, minimal Debian server from a terminal: LUKS, LVM, `debootstrap`, SSH on port 4242 and a sudo user.

Written for the Born2beRoot subject, version 5.1, and tested with VirtualBox 7.0 on an x86_64 host and Debian 13 (trixie), BIOS/MBR (EFI off). The steps are not tied to those versions: the release name is read from the live ISO instead of being typed in, so a newer release should follow the same steps.

> [!TIP]
> **In a hurry?** Skip section 1 and jump straight to [2.1](#21-download-the-live-iso), then follow the blocks in order. Everything you skip is explanation. Two things section 1 would have told you: variables vanish whenever you open a new shell or enter the chroot, so re-paste the variables block of the phase you are in, and the 📍 banner above each step says where it runs (host, live ISO or chroot). The one decision on the way is the layout at [4.0](#40-set-the-variables): mandatory, unless you are going for the bonus.

## Why not just use the installer?

The Debian installer works fine. This guide exists because building the system by hand shows you how each layer fits together, and because the manual way is safer than it looks.

- **No misclicks.** In the installer, a wrong menu entry or a skipped step can mean redoing the whole thing, and you may not notice until the end. Here you paste a block, and every phase ends with a command (`lsblk`, `fdisk -l`, `cat /mnt/etc/fstab`) that shows what you really got before you move on.
- **No typos.** You never retype device names, sizes or config lines from memory. You copy them, and the variables block means each name is written exactly once.
- **The same result every time.** Same names, same sizes, same layout, on every run. If something goes wrong, [section 10](#10-start-over) wipes the VM, and the second attempt is the same pastes again, not a new round of clicking.
- **No guesswork.** Every command has a reason and every installed package has a purpose. The steps were tested and analyzed, so nothing here is "run it and hope it works".
- **You know where everything came from.** After a GUI install you look at the finished system and can't tell how each piece got there: which step created that partition, that user, that config file. Here every component exists because of a command you ran, so you can trace anything on the machine back to the line that made it, and inspect or understand it by reading that line.
- **The most minimal Debian possible.** `--variant=minbase` is the smallest set debootstrap offers: the essential packages plus what `apt` needs, nothing else. The installer starts from a bigger default set and adds its own helper packages and recommended packages on top, even when you untick every task, and you only find out later what ended up on your machine. Here every extra package is one you typed yourself, so you can explain it. Fewer packages also means less to update and less to attack.
- **It is a real skill.** When a server refuses to boot, the usual fix is to boot a live ISO, unlock the disk, activate LVM, enter a chroot and reinstall GRUB. You do exactly that here, so it won't be new to you the day you need it.
- **Bragging rights.** You can brag that you installed Debian the hardcore way.

## Contents

1. [Before you start](#1-before-you-start)
2. [Download the ISO and create the VM](#2-download-the-iso-and-create-the-vm)
3. [Boot the live ISO and get SSH](#3-boot-the-live-iso-and-get-ssh)
4. [Partition, encrypt and mount](#4-partition-encrypt-and-mount)
5. [Install the base system](#5-install-the-base-system)
6. [Configure the system in the chroot](#6-configure-the-system-in-the-chroot)
7. [Shut down and detach the ISO](#7-shut-down-and-detach-the-iso)
8. [First boot](#8-first-boot)
9. [Signature and clone](#9-signature-and-clone)
10. [Start over](#10-start-over)
11. [What's next](#11-whats-next)

## 1. Before you start

### How this guide works

- Every phase starts with a small variables block. Variables vanish when you open a new shell, enter the chroot or reconnect over SSH, so re-paste the block whenever that happens.
- A banner such as "📍 Live ISO, as root" tells you where a step runs.
- `jdoe` is a placeholder for your own login. Three steps need you to change it before you paste: 6.2, 8.2 and 8.6.
- If something goes wrong and you want to start over from zero, [section 10](#10-start-over) has the commands that wipe the VM and keep the ISO.

### Terms you should know

This guide explains why each step is there, not what every term means. Before you start, make sure you can say in a sentence what each of these is, and look up the ones you can't (the Arch Wiki and the Gentoo Wiki cover most of them well):

- **Virtualization:** NAT and port forwarding, ISO and live ISO, `.vdi` disk image, clone vs snapshot
- **Disks:** MBR, BIOS vs EFI, primary, extended and logical partitions, ext4, swap, mounting, `/etc/fstab`
- **Encryption and volumes:** LUKS, LVM (physical volume, volume group, logical volume)
- **System and network:** SSH, sudo, AppArmor, systemd, SHA-1

### Pick a layout

You build one of two layouts. Pick now, because it decides a few lines in section 4.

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
    LV4 ~~~ PAD[" <br/> <br/> "]
    classDef hidden fill:none,stroke:none,color:none
    class PAD hidden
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
    G ~~~ PAD["xxxxxxxxxxxxxxxxxxxx<br/>x<br/>x<br/>x"]
    classDef hidden fill:none,stroke:none,color:transparent
    class PAD hidden
```

### Variables used in this guide

| Variable | Meaning | Default | Set in |
|---|---|---|---|
| `VG` | LVM volume group name | `LVMGroup` | section 4 |
| `LVS` | ordered list of `name:mountpoint` for every logical volume that gets a filesystem | depends on layout | section 4 |
| `LOGIN` | your username; the hostname is `LOGIN` followed by `42` | `jdoe` | section 6 |
| `CODENAME` | Debian release name, read from the live ISO | `trixie` | sections 5 and 6 |
| `TIMEZONE` | a name from the tz database | `Africa/Casablanca` | section 6 |
| `DIR` | the one host folder that holds everything VirtualBox-related: ISO, VM config, disk, clone (host side) | `$HOME/goinfre/born2beroot` | section 2 |
| `VM` | VM name, used by every `VBoxManage` call (host side) | `b2b-debian` | section 2 |
| `ISO` | absolute path of the live ISO (host side) | `$DIR/debian-live-...-standard.iso` | section 2 |
| `DISK` | path of the VM's `.vdi` (host side) | `$DIR/$VM/$VM.vdi` | section 2 |

## 2. Download the ISO and create the VM

**📍 Host terminal**

Everything this guide creates on the host lives in one folder, `~/goinfre/born2beroot/`: the ISO, the VM's settings file and logs, its disk, and the clone from section 9. To clean up, unregister the VMs with `VBoxManage unregistervm "$VM" --delete` (and the same for the `-eval` clone), then delete the folder.

> [!NOTE]
> **Not on a 42 cluster machine?** `~/goinfre` is only the 42 convention for a big, non-synced folder. On your own computer it is just a folder that gets created for you, so every command here works as written.

### 2.1 Download the live ISO

```bash
DIR=$HOME/goinfre/born2beroot
mkdir -p "$DIR"
URL=https://cdimage.debian.org/debian-cd/current-live/amd64/iso-hybrid
ISO=$(curl -sL "$URL/" | grep -o 'debian-live-[0-9.]\+-amd64-standard\.iso' | head -1)
wget -N -P "$DIR" "$URL/$ISO"
ISO=$DIR/$ISO
```

This fetches the current standard live image (around 2 GB). `DIR` is the project folder from the note above. `mkdir -p` creates it (and `~/goinfre` if needed) and does nothing if it already exists. `-P` tells `wget` to save the file into that directory, whatever your current directory is, and `-N` skips the download if you already have an up-to-date copy there. `ISO` ends up as the absolute path of the file in `$DIR`, which is what the `VBoxManage` call in 2.2 needs.

> [!NOTE]
> This is not the ISO most people download to install Debian. That one is the **netinst** image, which boots the Debian installer. The live image boots a ready-to-use Debian that runs from the ISO, and you work from it to build your own system by hand. Section 3 relies on it (the `user` account with the password `live`), so the netinst image will not work with this guide.

### 2.2 Create the VM

```bash
VM=b2b-debian
DISK="$DIR/$VM/$VM.vdi"
VBoxManage createvm --name "$VM" --basefolder "$DIR" --ostype Debian_64 --default --register &&
VBoxManage modifyvm "$VM" --memory 1024 &&
VBoxManage modifyvm "$VM" --natpf1 "ssh,tcp,127.0.0.1,2222,,22" &&
VBoxManage createmedium disk --filename "$DISK" --size 4096 &&
VBoxManage storageattach "$VM" --storagectl SATA --port 0 --device 0 --type hdd --medium "$DISK" &&
VBoxManage storageattach "$VM" --storagectl SATA --port 1 --device 0 --type dvddrive --medium "$ISO"
```

The `&&` chain stops at the first failure. If `createvm` complains, the name is already taken by an older VM: remove it (`VBoxManage unregistervm "$VM" --delete`) or change `VM`. `--basefolder` makes VirtualBox create the VM's own folder inside `$DIR` instead of the default `~/VirtualBox VMs`, so the `.vbox` settings file, the logs and any future snapshots go to `$DIR/$VM/`, and so does the disk, since `DISK` points there. The disk is a sparse 4 GB `.vdi`, so it only takes real space on your host as the guest writes to it.

The NAT rule forwards host port 2222 to the guest's SSH. It points at guest port 22, where the live system's SSH listens. In 7.3 you repoint it to 4242, where the installed system's SSH listens, so 2222 is the only host port you use in this guide. `127.0.0.1` keeps the forward private to your machine.

## 3. Boot the live ISO and get SSH

You type into the VirtualBox window only in 3.2, for one Enter keypress at the end of 7.2, and at the disk passphrase prompt in 8.1. Everything else runs over SSH.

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

> [!NOTE]
> This is the only command you run in the VirtualBox window. The VM window can't take pasted text, so from here on you work over SSH from your host terminal, where you can paste every block in the rest of the guide.

### 3.3 Connect from your host terminal

**📍 Host terminal**

```bash
ssh -p 2222 user@localhost
```

The password is `live`.

<details>
<summary>Troubleshooting: "REMOTE HOST IDENTIFICATION HAS CHANGED"</summary>

Every boot of the live ISO is a brand new machine with brand new SSH host keys, and the installed system has yet another set. If you built a system before and started over with [section 10](#10-start-over), your host still remembers the old key for port 2222 and `ssh` refuses to connect. Delete the stale entry and connect again:

```bash
ssh-keygen -R "[localhost]:2222"
ssh -p 2222 user@localhost
```

SSH stores entries for non-default ports as `[host]:port`, which is why the brackets are needed. `ssh-keygen -R` removes every stored key for that host and port, even when your `known_hosts` file is hashed (the default on many systems, where hostnames are stored as unreadable hashes and a `sed` or `grep` on the name would find nothing). It keeps a backup of the old file in `~/.ssh/known_hosts.old`.

</details>

### 3.4 Become root

**📍 Live ISO, as root**

```bash
sudo -i
```

## 4. Partition, encrypt and mount

**📍 Live ISO, as root**

### 4.0 Set the variables

> [!IMPORTANT]
> This step is required, even though both blocks below are collapsed. Expand the one for the layout you picked in section 1 and paste that block, and only that one: the other is the alternative, not a follow-up.

<details>
<summary>Mandatory layout</summary>

```bash
VG=LVMGroup
LVS=(root:/ home:/home)
```

</details>

<details>
<summary>Bonus layout</summary>

```bash
VG=LVMGroup
LVS=(root:/ home:/home var:/var var-log:/var/log srv:/srv tmp:/tmp)
```

</details>

`LVS` is read in order. `root` comes first because everything else is mounted under it, and in the bonus layout `var` comes before `var-log` for a reason you will meet in 4.7. Swap is not in the list because it is not mounted anywhere.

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

This creates `sda1` (primary, 256 MB, for `/boot`), `sda2` (extended, all the rest) and `sda5` (logical, inside `sda2`, for LUKS). Check the result:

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

cryptsetup asks you to confirm by typing `YES` in capitals, then asks for the passphrase twice. The subject's strong password policy covers the accounts on the machine, not this passphrase, so it can be as short and simple as you like. The label `cryptroot` is how `/etc/crypttab` will find this partition later, so keep it exactly as written.

> [!WARNING]
> Write the passphrase down somewhere safe before you continue. You need it to unlock the disk at every boot, and your evaluator will need it at the defense. Unlike the root and user passwords, which you can reset from a live ISO, this one cannot be recovered: if you forget it, the data is gone for good, and the only option is to start over from section 4.

```bash
cryptsetup open /dev/sda5 sda5_crypt
```

This asks for the passphrase and creates `/dev/mapper/sda5_crypt`, the decrypted view of the partition.

### 4.5 Create the volume group and the logical volumes

```bash
vgcreate "$VG" /dev/mapper/sda5_crypt
```

vgcreate turns the decrypted device into an LVM physical volume on the way. The last line it prints should be:

<details>
<summary>Expected last line</summary>

```text
  Volume group "LVMGroup" successfully created
```

</details>

If you get an error instead, `VG` is most likely not set in this shell. Re-paste the variables block from [4.0](#40-set-the-variables) and run the command again.

Now carve it up. Sizes:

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

> [!IMPORTANT]
> This step is required, even though both blocks below are collapsed: this is where the logical volumes get created. Expand the one for your layout and run that block, and only that one. Running both would fail on the second `swap`, because the volume already exists.

<details>
<summary>Mandatory layout</summary>

```bash
lvcreate -L 256M -n swap "$VG"
lvcreate -L 256M -n home "$VG"
lvcreate -l 100%FREE -n root "$VG"
```

</details>

<details>
<summary>Bonus layout</summary>

```bash
lvcreate -L 256M -n swap "$VG"
lvcreate -L 256M -n home "$VG"
lvcreate -L 1G -n var "$VG"
lvcreate -L 128M -n srv "$VG"
lvcreate -L 256M -n tmp "$VG"
lvcreate -L 256M -n var-log "$VG"
lvcreate -l 100%FREE -n root "$VG"
```

</details>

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

Turning swap on now is not just tidiness. `genfstab` in section 5 reports what is active, and it needs to see swap.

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
```

Order matters here. Root has to be mounted first, and in the bonus layout `/var` has to be mounted before `/var/log`. Mount them the other way round and `/var` covers your log volume, which then sits there unreachable and quietly empty. The `LVS` order already takes care of it.

<!--
No chmod 1777 on /tmp is needed here. A fresh ext4 volume is 755, but debootstrap unpacks base-files onto the mounted /tmp volume and dpkg sets the mode to 1777 by itself.
If you ever want it explicitly, add this line inside the loop:
  [ "$mp" = /tmp ] && chmod 1777 "/mnt$mp"
(it makes the loop end with a non-zero status whenever the last entry is not /tmp, which is harmless)
-->

Check with `lsblk`: every logical volume should be mounted under `/mnt`, and swap should show as `[SWAP]`.

## 5. Install the base system

**📍 Live ISO, as root**

### 5.1 Run debootstrap

```bash
CODENAME=$(. /etc/os-release && echo "$VERSION_CODENAME")
debootstrap --variant=minbase "$CODENAME" /mnt http://deb.debian.org/debian
```

The first line reads the release name (`trixie`) from the live system itself, so the installed system always matches the ISO you booted. The `. /etc/os-release` runs inside `$(...)` so its other variables do not leak into your shell. `debootstrap` then downloads and unpacks a minimal Debian into `/mnt`, which is your new root filesystem. It takes a few minutes depending on your connection. If it fails or gets interrupted, start over with [section 10](#10-start-over).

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

> [!IMPORTANT]
> Change `jdoe` to your own login before you paste this block. The hostname, your user account and the SSH commands later all come from it.

```bash
LOGIN=jdoe
TIMEZONE=Africa/Casablanca
export DEBIAN_FRONTEND=noninteractive
PS1='\[\e[01;31m\]chroot@\h\[\e[00m\]:\[\e[01;34m\]\w\[\e[00m\]\$ '
```

`DEBIAN_FRONTEND=noninteractive` stops package installs from opening dialog screens. The `PS1` line makes the prompt red and starts it with `chroot@`, so you can always tell this shell from the live one.

### 6.3 Package sources

**📍 Inside the chroot**

`debootstrap` only configures the main suite, so `/etc/apt/sources.list` holds a single line right now. The Debian installer would also add the `updates` and `security` suites. Without them, this system would never receive security fixes, so add them before installing anything else:

```bash
CODENAME=$(. /etc/os-release && echo "$VERSION_CODENAME")
cat >> /etc/apt/sources.list <<EOF
deb http://deb.debian.org/debian ${CODENAME}-updates main
deb http://security.debian.org/debian-security ${CODENAME}-security main
EOF
apt update
```

`CODENAME` is read again because the chroot is a new shell, and the variable from section 5 did not come along. The heredoc delimiter is not quoted, on purpose, so the shell fills in `${CODENAME}`. `apt update` refreshes the package lists, so everything installed from here on, the kernel included, comes from the updated suites. Check with `cat /etc/apt/sources.list`: it should now list three lines.

### 6.4 Locale

**📍 Inside the chroot**

```bash
apt -y install locales
```

```bash
sed -i 's/^# \(en_US.UTF-8 UTF-8\)/\1/' /etc/locale.gen
locale-gen
```

The `sed` command removes the leading `# ` from the `en_US.UTF-8 UTF-8` line in `/etc/locale.gen`, and `locale-gen` then builds that locale.

### 6.5 Timezone

```bash
ln -sf "/usr/share/zoneinfo/$TIMEZONE" /etc/localtime
```

### 6.6 Hostname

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

### 6.7 Disk unlock configuration

**📍 Inside the chroot**

This step has to happen before the kernel goes in. The kernel's initramfs is generated at install time, and it only knows about your encrypted disk if `crypttab` is already there.

```bash
apt -y install cryptsetup-initramfs lvm2
```

```bash
echo "sda5_crypt LABEL=cryptroot none luks,initramfs" > /etc/crypttab
```

### 6.8 SSH on port 4242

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

### 6.9 Users and passwords

```bash
groupadd user42
useradd -m -s /bin/bash -G sudo,user42 "$LOGIN"
```

Now set the passwords. Each command prompts twice:

```bash
passwd root
```

```bash
passwd "$LOGIN"
```

These are placeholders until the password policy is in place (see section 11).

> [!TIP]
> Don't think too hard about these two. Pick something simple and short, because the subject makes you change both the root password and your user's password once the password policy is in place, so they won't stay. Just remember them until then.

### 6.10 sudo

```bash
apt -y install sudo
```

Your user is already in the `sudo` group, which is enough for sudo to work. Hardening its rules comes later.

### 6.11 Kernel and bootloader

```bash
apt -y install grub-pc
apt -y install linux-image-amd64
```

Installing the kernel generates the initramfs using the `crypttab` from 6.7, and it also brings AppArmor along, which the subject wants running at boot. Then install GRUB to the disk and generate its config:

```bash
grub-install --target=i386-pc /dev/sda
update-grub
```

### 6.12 Network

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

### 6.13 Leave the chroot

```bash
exit
```

The red prompt disappears and you are back in the live shell.

## 7. Shut down and detach the ISO

**📍 Live ISO, as root**

### 7.1 Give the installed system a DNS server

```bash
echo "nameserver 10.0.2.3" > /mnt/etc/resolv.conf
```

The installed system has no resolver configured, so we hand it VirtualBox's built-in DNS server for NAT networks. This goes after leaving the chroot because while you are inside, `arch-chroot` puts the live system's resolver file over the target's, so the real file is only reachable from outside.

### 7.2 Unmount and close, in this order

```bash
VG=LVMGroup
umount -R /mnt
swapoff "/dev/$VG/swap"
vgchange -an "$VG"
cryptsetup close sda5_crypt
poweroff
```

Each command undoes one layer of section 4 from the top down: filesystems, swap, volume group, LUKS. Skip a layer and the next one complains that the device is busy. `poweroff` ends your SSH session and starts shutting the VM down.

The live image then stops at this prompt in the VirtualBox window, and the VM stays on until you answer it:

```text
Please remove the live-medium, close the tray (if any) and press ENTER to continue:
```

Ignore the part about removing the medium, because you detach the ISO from the host in 7.3, once the VM is off. Switch to the VirtualBox window, press Enter, and wait until the VM has powered off and its window has closed before you go on to 7.3.

### 7.3 Detach the ISO and repoint the SSH forward

**📍 Host terminal**

```bash
VM=b2b-debian
VBoxManage storageattach "$VM" --storagectl SATA --port 1 --device 0 --type dvddrive --medium none &&
VBoxManage modifyvm "$VM" --natpf1 delete ssh &&
VBoxManage modifyvm "$VM" --natpf1 "ssh,tcp,127.0.0.1,2222,,4242"
```

If the ISO stays attached, the VM may boot into the live system again instead of your install.

VirtualBox cannot edit a forwarding rule in place, so the second line deletes the rule created in 2.2 (the name `ssh` has to match) and the third adds it back with the same host port 2222 but pointing at guest port 4242, where the installed system's SSH listens. `modifyvm` only works while the VM is powered off, which it is at this point. If you skip this swap, `ssh -p 2222` to the installed system in 8.2 just fails to connect, because the forward still points at port 22 and nothing listens there.

## 8. First boot

### 8.1 Start the VM and unlock the disk

**📍 Host terminal, then the VirtualBox window**

```bash
VM=b2b-debian
VBoxManage startvm "$VM"
```

The VM window shows a passphrase prompt:

```text
Please unlock disk sda5_crypt:
```

Type the LUKS passphrase and wait until the login prompt appears. Do not log in there: this is the last time you need the VirtualBox window, and everything from here on runs over SSH from your host.

### 8.2 Connect over SSH

**📍 Host terminal**

> [!IMPORTANT]
> Replace `jdoe` with your own login in the command below.

```bash
ssh -p 2222 jdoe@localhost
```

Expect `ssh` to refuse with "REMOTE HOST IDENTIFICATION HAS CHANGED": the key your host stored in 3.3 belongs to the live ISO, not to the installed system. Run the fix from the box below, then connect again, accept the new fingerprint and enter the user password you set in 6.9. You are in on port 4242 through the forward. Stay connected for 8.3 and 8.4.

<details>
<summary>Troubleshooting: "REMOTE HOST IDENTIFICATION HAS CHANGED"</summary>

You see this on every first connection to the installed system, because your host remembers the live ISO's key for port 2222 and the installed system has a different one. It also happens after a rebuild with [section 10](#10-start-over), for the same reason. Delete the stale entry and connect again:

```bash
ssh-keygen -R "[localhost]:2222"
ssh -p 2222 jdoe@localhost
```

Replace `jdoe` with your own login again. The brackets are needed because the port is not 22, and `ssh-keygen -R` works on hashed and plain `known_hosts` files alike. The root attempt in 8.5 goes to the same host and port, so this one fix covers it too.

</details>

### 8.3 Check the system

**📍 Installed system, over SSH as your user**

```bash
hostname
id
head -n 2 /etc/os-release
```

<details>
<summary>Expected output</summary>

Shown for the login `jdoe`. Yours will show your own login instead.

```text
jdoe42
uid=1000(jdoe) gid=1001(jdoe) groups=1001(jdoe),27(sudo),1000(user42)
PRETTY_NAME="Debian GNU/Linux 13 (trixie)"
NAME="Debian GNU/Linux"
```

</details>

### 8.4 Compare with the subject's lsblk

**📍 Installed system, over SSH as your user**

```bash
lsblk
```

Compare yours with the block for your layout. Disk sizes and the exact numbers will differ a little, and the minor numbers and the order of the logical volumes can differ too. Names, types and mount points should match, and they should match the structure of the examples in the subject.

> [!NOTE]
> Don't skip this check because the expected outputs are collapsed. Expand the one for your layout and compare; ignore the other.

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
NAME                    MAJ:MIN RM  SIZE RO TYPE  MOUNTPOINTS
sda                       8:0    0    4G  0 disk
├─sda1                    8:1    0  256M  0 part  /boot
├─sda2                    8:2    0    1K  0 part
└─sda5                    8:5    0  3.7G  0 part
  └─sda5_crypt          254:0    0  3.7G  0 crypt
    ├─LVMGroup-swap     254:1    0  256M  0 lvm   [SWAP]
    ├─LVMGroup-home     254:2    0  256M  0 lvm   /home
    ├─LVMGroup-var      254:3    0    1G  0 lvm   /var
    ├─LVMGroup-srv      254:4    0  128M  0 lvm   /srv
    ├─LVMGroup-tmp      254:5    0  256M  0 lvm   /tmp
    ├─LVMGroup-var--log 254:6    0  256M  0 lvm   /var/log
    └─LVMGroup-root     254:7    0  1.6G  0 lvm   /
```

`var--log` has two dashes because LVM doubles the dash in the name when it builds the device-mapper name. The subject's example shows the same.

</details>

### 8.5 Confirm that root cannot log in over SSH

**📍 Host terminal**

Leave the session from 8.2 with `exit`, then try root (if `ssh` complains that the host identification has changed, use the fix from the 8.2 troubleshooting box):

```bash
ssh -p 2222 root@localhost
```

<details>
<summary>Expected output</summary>

```text
root@localhost's password:
Permission denied, please try again.
```

</details>

### 8.6 Optional: SSH passwordless login

**📍 Host terminal**

This is a convenience for your own work on the VM. Skip it if you don't care about typing the password. It must happen before section 9, because it writes a file to the VM's disk.

> [!IMPORTANT]
> Replace `jdoe` with your own login in the command below.

```bash
[ -f ~/.ssh/id_ed25519 ] || ssh-keygen -t ed25519
ssh-copy-id -p 2222 jdoe@localhost
```

The first line creates a key pair on your host, but only if you don't already have one (it asks for an optional passphrase, and pressing Enter twice means none). `ssh-copy-id` logs in once with the password from 6.9 and appends your public key to `~jdoe/.ssh/authorized_keys` on the VM, with the right permissions. Check that it worked:

```bash
ssh -p 2222 jdoe@localhost
```

You should land in a shell without being asked for the account password. If you gave the key a passphrase, you are asked for that instead, which is your key's passphrase, not the account password.

> [!NOTE]
> No config tinkering needed in `/etc/ssh`: sshd accepts keys out of the box.

## 9. Signature and clone

Your submission includes a `signature.txt` with the SHA-1 hash of the VM's `.vdi` disk file. The hash is compared with your VM at the defense.

> [!CAUTION]
> Hash the `.vdi` only with the VM powered off, and never boot the original VM after that. Any boot writes to the disk, the hash changes, and a signature that does not match gives grade 0.
>
> The evaluator must work on a clone, never on the original. Once the evaluation is over, delete the clone together with its files, so that only the original remains.

> [!WARNING]
> Before you hash anything, make sure the VM is really, really **OFF**. Not paused, not saving its state, not "about to shut down": fully powered off, with its window closed. Check it twice. If you are not sure, it is not off yet.

**📍 Host terminal**

```bash
DIR=$HOME/goinfre/born2beroot
VM=b2b-debian
DISK="$DIR/$VM/$VM.vdi"
sha1sum "$DISK"
```

Paste the result into `signature.txt`. Then make the clone the evaluator will use. This guide leaves that part to you: familiarize yourself with cloning a VM in the VirtualBox GUI (right-click the VM, then **Clone**) and make a **full** clone, not a linked one, which keeps depending on the original disk.

> [!IMPORTANT]
> Put the cloned image in `~/goinfre` too. Storage outside `~/goinfre` isn't enough, so do not leave the clone in VirtualBox's default `~/VirtualBox VMs` folder. Set the clone's path to a folder inside `~/goinfre` in the clone wizard.

## 10. Start over

<details>
<summary>Wipe the VM and start from zero</summary>

If something went wrong and the VM is beyond saving and you want a clean slate, this deletes the VM, its disk and the evaluator clone (if you already made one). The ISO stays where it is, so you do not download it again.

**📍 Host terminal**

```bash
DIR=$HOME/goinfre/born2beroot
VM=b2b-debian
VBoxManage controlvm "$VM" poweroff
VBoxManage unregistervm "$VM" --delete
VBoxManage unregistervm "${VM}-eval" --delete
rm -rf "${DIR:?}/${VM:?}" "${DIR:?}/${VM:?}-eval"
```

The `poweroff` line fails if the VM is not running, and the `-eval` line fails if you never made a clone. Both errors are expected, so ignore them. `unregistervm --delete` removes the VM from VirtualBox together with its files, and the `rm -rf` sweeps up anything left behind, for example when `createvm` failed halfway. The `${DIR:?}` and `${VM:?}` parts make the command abort if a variable is empty, so a lost variable can never turn it into a `rm -rf` of the wrong folder. The ISO sits next to the VM folders in `$DIR` and is never touched.

Then go back to [section 2.1](#21-download-the-live-iso). The download is skipped because the ISO is already there, and the rest of section 2 rebuilds the VM.

</details>

## 11. What's next

The installed system is deliberately bare. Install what you will need for the rest of the subject:

- **A text editor:** you need one to edit the config files for the password policy and the sudo rules. Install it with `sudo apt install nano`, or `vim` if you prefer it.
- **`man`:** install it with `sudo apt install man-db` when you need the manuals.
- **A scheduler for `monitoring.sh`:** the subject wants it to broadcast to all terminals (with `wall`) at startup and then every 10 minutes, and nothing on the minimal system runs it for you. Pick one of two options:
  - **cron:** install it with `sudo apt install cron`. This is the one the subject points at ("take a look at `cron`").
  - **A systemd timer:** nothing to install, since systemd is already there. You write a `.service` that runs the script and a `.timer` that starts it at boot and every 10 minutes.

Whichever you pick, be ready to explain it at the defense.

> [!IMPORTANT]
> Once the password policy is in place, the subject requires you to change all passwords on the machine, root included. The ones you set in 6.9 are placeholders.

---

> [!NOTE]
> **This is where the guide ends, and where you take over.**
>
> This guide was never meant to hold your hand through the whole Born2beRoot
> project. It only gives you another way to install Debian. What you have now
> is an encrypted, minimal base system. Everything else the subject asks for is
> yours to do: the firewall, the password policy, the sudo rules,
> `monitoring.sh`, the README and, if you go for it, the bonus. Read the subject
> again, go through it item by item, and make sure you can explain every choice
> at the defense.
>
> Good luck.
