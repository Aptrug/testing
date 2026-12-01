# Encrypted LVM Debian 13 from scratch with debootstrap in VirtualBox

A step-by-step guide to building a minimal Debian 13 (trixie) server by hand: LUKS encryption, LVM inside it, an unencrypted `/boot`, GRUB on a BIOS/MBR disk, SSH on port 4242 and a sudo user. We skip the Debian installer on purpose. Doing it manually takes longer, and it is the only way to have a real answer when someone asks what each piece does.

Tested with: VirtualBox 7.0 on an x86_64 host, Debian 13 (trixie), BIOS/MBR (EFI off). Menus may differ in other VirtualBox versions. UTM and ARM hosts are out of scope.

Before you start, check on the [Debian releases page](https://www.debian.org/releases/) that trixie is still the latest stable release. If it is not, codenames and package names below may need updating.

## Contents

1. [Before you start](#1-before-you-start)
2. [Download the ISO and create the VM](#2-download-the-iso-and-create-the-vm)
3. [Boot the live ISO and get SSH](#3-boot-the-live-iso-and-get-ssh)
4. [Partition, encrypt and mount](#4-partition-encrypt-and-mount)
5. [Install the base system](#5-install-the-base-system)
6. [Configure the system in the chroot](#6-configure-the-system-in-the-chroot)
7. [Tear down and detach the ISO](#7-tear-down-and-detach-the-iso)
8. [First boot](#8-first-boot)
9. [Signature and clone](#9-signature-and-clone)
10. [Recovery: if your session drops or something breaks](#10-recovery-if-your-session-drops-or-something-breaks)
11. [What's next](#11-whats-next)

## 1. Before you start

> [!CAUTION]
> Never install X.org, Wayland or any other graphics server on this machine. The project subject gives grade 0 for it. This guide only builds a text-mode system, so do not add a desktop later "just to try it".

> [!CAUTION]
> Never take a VirtualBox snapshot of this VM, not even as a safety net before a risky step. The subject forbids snapshots, and a detected snapshot gives grade 0.

### How this guide works

- Each code block holds one command, or one tight group of commands that belong together. Paste it as is.
- Expected output lives in separate `text` blocks, mostly collapsed. Open them when you want to compare.
- Every phase starts with a small variables block. Variables vanish when you open a new shell, enter the chroot or reconnect over SSH, so re-paste the block whenever that happens.
- Passwords and the disk passphrase never appear here. You type them at the prompts.
- Every file edit uses nano. If you live in vim, you are hardcore and do not need our help anyway.
- A banner such as "📍 Live ISO, as root" tells you where a step runs. Running a step in the wrong place is the quickest way to ruin an afternoon.

### Pick a layout

You build one of two layouts. Pick now, because it decides the VM disk size and a few lines in section 4.

| | Mandatory layout | Bonus layout |
|---|---|---|
| `/boot` | `sda1`, 256 MB, not encrypted | same |
| Inside LVM | `root`, `swap`, `home` | `root`, `swap`, `home`, `var`, `var-log`, `srv`, `tmp` |
| VM disk size | 4 GB | 6 GB |

Everything except three things is identical for both: the sizes table, the `lvcreate` block and the VM disk size. You also set one ordered variable, `LVS`, which lists each logical volume with its mount point. The `mkfs`, mount and fstab steps loop over it, so those blocks are the same on both paths.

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
| `VG` | LVM volume group name | `LVMGroup` | section 4 |
| `LVS` | ordered list of `name:mountpoint` for every logical volume that gets a filesystem | depends on layout | section 4 |
| `LOGIN` | your username; the hostname is `LOGIN` followed by `42` | `wil` | section 6 |
| `TIMEZONE` | a name from the tz database | `UTC` | section 6 |

## 2. Download the ISO and create the VM

**📍 Host, in your browser and the VirtualBox window**

### 2.1 Download the live ISO

Get the standard flavour of the Debian live image (text only, around 2 GB) from the [official image directory](https://cdimage.debian.org/debian-cd/current-live/amd64/iso-hybrid/). The file is called `debian-live-13.x.y-amd64-standard.iso`, where x.y is the current point release.

### 2.2 Create the VM

In VirtualBox Manager click New and fill in the wizard like this:

| Wizard page | Field | Value |
|---|---|---|
| Name and Operating System | Name | `born2beroot` |
| | Folder | leave the default |
| | ISO Image | the file you just downloaded |
| | Type | Linux |
| | Subtype | Debian |
| | Version | Debian (64-bit) |
| | Skip Unattended Installation | ticked |
| Hardware | Base Memory | 1024 MB |
| | Processors | 1 |
| | Enable EFI (special OSes only) | unticked, we are on BIOS/MBR |
| Virtual Hard Disk | Create a Virtual Hard Disk Now | selected |
| | Disk Size | 4 GB for the mandatory layout, 6 GB for the bonus layout |
| | Pre-allocate Full Size | unticked |

Click Finish but do not start the VM yet. Leave the network adapter on its default, NAT. The disk is a sparse `.vdi` file, so it only takes real space on your host as the guest writes to it.

## 3. Boot the live ISO and get SSH

Typing into the VirtualBox window is fine for about three commands. After that you want a real terminal with copy and paste, so we set up SSH first.

### 3.1 Boot and log in

**📍 Live ISO console (the VirtualBox window)**

Start the VM and pick the first entry in the boot menu, the live system. You land on a text console. The live image has a default account: user `user`, password `live`. If the console already shows a shell for `user`, carry on.

### 3.2 Install SSH, tmux and nano, and set a password

**📍 Live ISO console (the VirtualBox window)**

No variables in this phase.

```bash
sudo apt install -y openssh-server tmux nano
```

```bash
sudo passwd user
```

You are prompted twice for the new password. The live account password is public knowledge, so set your own.

<details>
<summary>Troubleshooting: apt cannot find a package or returns 404</summary>

The package lists inside a live image can be older than the mirror. Refresh them and run the install again:

```bash
sudo apt update
```

</details>

### 3.3 Forward a port from your host

**📍 Host, VirtualBox**

The VM sits behind NAT, so your host cannot reach it until you forward a port. Open the VM's network settings (Devices, Network, Network Settings in the VM window, or Settings, Network in the Manager), expand Advanced under Adapter 1 and click Port Forwarding. Add this rule:

| Name | Protocol | Host IP | Host Port | Guest IP | Guest Port |
|---|---|---|---|---|---|
| `live-ssh` | TCP | `127.0.0.1` | `2222` | leave empty | `22` |

VirtualBox accepts NAT rule changes while the VM runs. If the button is greyed out on your version, power the VM off, add the rule, boot again and repeat 3.1 and 3.2.

Later you add a second rule, host `2223` to guest `4242`, for the installed system. The host ports differ because the two systems are different machines: they listen on different guest ports (22 and 4242) and have different SSH host keys. Separate host ports keep your `known_hosts` file from arguing with you, and you can keep both rules around in case you need to hop back into a live ISO for repairs. The Host IP `127.0.0.1` keeps the forward private to your own machine.

### 3.4 Connect from your host terminal

**📍 Host terminal**

```bash
ssh -p 2222 user@127.0.0.1
```

Answer `yes` to the fingerprint question, then type the password you set. From here on, stay in this terminal and treat the VirtualBox window as a monitor.

<details>
<summary>Troubleshooting: "REMOTE HOST IDENTIFICATION HAS CHANGED"</summary>

Every boot of the live ISO is a brand new machine with brand new SSH host keys, so your host remembers a key that no longer matches. Remove the old entry and connect again:

```bash
ssh-keygen -R "[127.0.0.1]:2222"
```

</details>

### 3.5 Become root and start tmux

**📍 Live ISO, as root**

```bash
sudo -i
```

```bash
tmux new -s install
```

An SSH session that dies in the middle of debootstrap leaves you with a half-built system and a bad mood. Inside tmux the work keeps running when the connection drops, and you reattach afterwards. The keys you need:

| Keys or command | What it does |
|---|---|
| `Ctrl-b` then `c` | open a new window |
| `Ctrl-b` then `0` or `1` | switch to window 0 or window 1 |
| `Ctrl-b` then `d` | detach and leave everything running |
| `tmux attach -t install` | reattach (log in, run `sudo -i` first) |

Everything from here on happens inside this tmux session.

## 4. Partition, encrypt and mount

**📍 Live ISO, as root (inside tmux)**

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

`LVS` is read in order. `root` comes first because everything else is mounted under it, and in the bonus layout `var` comes before `var-log` for a reason you will meet in 4.7. Swap is not in the list because it is not mounted anywhere.

### 4.1 Look at the disk

```bash
lsblk
```

The live image shows a few loop devices and `sr0` (the ISO). Ignore them. You want to see `sda` at your chosen size with no partitions under it.

### 4.2 Partition the disk with fdisk

```bash
fdisk /dev/sda
```

fdisk is interactive. Answer its prompts like this, in this order:

| Prompt | Your answer | Why |
|---|---|---|
| Command (m for help) | `o` | Create a new empty DOS (MBR) partition table. |
| Command (m for help) | `n` | New partition: this one becomes `/boot`. |
| Partition type, Select (default p) | Enter | Accept `p`, a primary partition. |
| Partition number (1-4, default 1) | Enter | Partition 1. |
| First sector | Enter | Accept the default (2048). That leaves the gap GRUB needs before the first partition. |
| Last sector | `+256M` | Size of `/boot`. |
| Command (m for help) | `n` | New partition: the extended container. |
| Partition type, Select (default p) | `e` | Extended. |
| Partition number (2-4, default 2) | Enter | Partition 2. |
| First sector | Enter | Accept the default. |
| Last sector | Enter | Take all remaining space. |
| Command (m for help) | `n` | New partition: the one that will hold LUKS. |
| First sector | Enter | With an extended partition in place and no room for another primary, fdisk skips the type question and creates logical partition 5. |
| Last sector | Enter | Take everything inside the extended partition. |
| Command (m for help) | `p` | Print the table and compare it with the expected output below. |
| Command (m for help) | `w` | Write the table to disk and exit. |

<details>
<summary>Expected output of p (for the 4 GB mandatory disk)</summary>

```text
Device     Boot  Start     End Sectors  Size Id Type
/dev/sda1         2048  526335  524288  256M 83 Linux
/dev/sda2       526336 8388607 7862272  3.7G  5 Extended
/dev/sda5       528384 8388607 7860224  3.7G 83 Linux
```

The 6 GB disk has the same layout with a larger `sda2` and `sda5`. Sizes and sector numbers shift a little with your disk, the structure does not.

</details>

fdisk has been asking people the same questions for decades. Answer them anyway.

### 4.3 Install the tools

```bash
apt install -y cryptsetup debootstrap arch-install-scripts
```

`cryptsetup` handles LUKS, `debootstrap` builds the Debian system, and `arch-install-scripts` gives us `genfstab` and `arch-chroot`. Yes, scripts from Arch are building a Debian. They are small shell scripts that happen to be packaged for Debian, so we use them.

### 4.4 Create and open the LUKS container

```bash
cryptsetup luksFormat --label cryptroot /dev/sda5
```

cryptsetup asks you to confirm by typing `YES` in capitals, then asks for the passphrase twice. The label `cryptroot` is how `/etc/crypttab` will find this partition later, so keep it exactly as written.

> [!WARNING]
> The passphrase prompt at boot uses a US keyboard layout, whatever layout you type with now. Choose an ASCII-only passphrase, ideally letters and digits, because punctuation moves around between layouts. Your evaluator will have to type this passphrase too, so make sure you can tell it to them.

If you forget the passphrase there is no recovery. The disk becomes a very expensive source of random bytes.

```bash
cryptsetup open /dev/sda5 sda5_crypt
```

This asks for the passphrase and creates `/dev/mapper/sda5_crypt`, the decrypted view of the partition.

<details>
<summary>Expected output of luksFormat</summary>

```text
WARNING!
========
This will overwrite data on /dev/sda5 irrevocably.

Are you sure? (Type 'yes' in capital letters): YES
Enter passphrase for /dev/sda5:
Verify passphrase:
```

The wording varies slightly between cryptsetup versions.

</details>

<details>
<summary>🛡️ Understand it: LUKS</summary>

LUKS is a disk encryption format. The partition starts with a header holding keyslots, and your passphrase unlocks one of them to reveal a master key. The master key does the real encrypting, which means you can change a passphrase without re-encrypting the disk. The kernel's dm-crypt does the work and exposes the decrypted data as a mapped device, here `/dev/mapper/sda5_crypt`.

Read more: [dm-crypt on the Gentoo wiki](https://wiki.gentoo.org/wiki/Dm-crypt).

</details>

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

<details>
<summary>🛡️ Understand it: LVM</summary>

LVM stacks three layers. Physical volumes (here the decrypted LUKS device) are pooled into a volume group (`LVMGroup`), and the group is sliced into logical volumes that behave like partitions but can be resized later. Because LVM sits inside one LUKS container, a single passphrase at boot unlocks every logical volume.

Read more: [LVM on the Gentoo wiki](https://wiki.gentoo.org/wiki/LVM).

</details>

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
[ -d /mnt/tmp ] && chmod 1777 /mnt/tmp
```

Order matters here. Root has to be mounted first, and in the bonus layout `/var` has to be mounted before `/var/log`. Mount them the other way round and `/var` covers your log volume, which then sits there unreachable and quietly empty. The `LVS` order already takes care of it.

The last line sets the sticky bit on `/tmp` if you have a separate one. On the mandatory layout there is no `/mnt/tmp` yet and the line does nothing.

<details>
<summary>🛡️ Understand it: why /boot is not encrypted</summary>

GRUB and the BIOS have to read the kernel and the initramfs before anything can ask for a passphrase, so those files must sit somewhere GRUB can read without help. Encrypting `/boot` as well is possible with GRUB but needs a different setup and is easy to get wrong. The cost of leaving it open is that someone with physical access could tamper with the kernel or the initramfs. The data stays unreadable, and for this project that is the accepted trade-off. `/boot` also sits outside LVM, which is the usual recommendation for a GRUB setup with LVM root.

</details>

Check the result:

```bash
lsblk
```

Every logical volume should show a mount point under `/mnt`, with swap as `[SWAP]`.

## 5. Install the base system

**📍 Live ISO, as root (inside tmux)**

No variables in this phase.

### 5.1 Run debootstrap

```bash
debootstrap --variant=minbase trixie /mnt http://deb.debian.org/debian
```

This downloads and unpacks a minimal Debian into `/mnt`, which is your new root filesystem. It takes a few minutes depending on your connection. This is the step where SSH sessions go to die, and the reason you are in tmux. If your connection drops, see [section 10](#10-recovery-if-your-session-drops-or-something-breaks).

<details>
<summary>Expected last line</summary>

```text
I: Base system installed successfully.
```

</details>

<details>
<summary>🛡️ Understand it: debootstrap</summary>

debootstrap downloads the `.deb` packages of a minimal Debian from a mirror and unpacks them into a directory, producing a system that is ready to be entered with chroot. The `minbase` variant installs only what is required and nothing else. It is Debian's counterpart of Arch's pacstrap.

</details>

### 5.2 Generate the fstab

```bash
genfstab -U /mnt > /mnt/etc/fstab
```

genfstab reads what is mounted under `/mnt` (and active swap) and writes one fstab line per filesystem, identified by UUID. It handles both layouts without changes. Look at the result:

```bash
cat /mnt/etc/fstab
```

You should see a line for every mounted filesystem plus swap, each starting with `UUID=`. Read more: [fstab on the Gentoo wiki](https://wiki.gentoo.org/wiki/Fstab).

## 6. Configure the system in the chroot

### 6.1 Enter the chroot

**📍 Live ISO, as root (inside tmux, window 0)**

```bash
arch-chroot /mnt
```

A chroot starts a shell that treats `/mnt` as `/`, so apt, systemctl and friends act on the new system as if it were the real machine. `arch-chroot` does the same as plain `chroot` and also mounts `/proc`, `/sys` and `/dev` for you. Read more: [chroot on the Gentoo wiki](https://wiki.gentoo.org/wiki/Chroot).

<details>
<summary>🛡️ Understand it: chroot</summary>

The kernel keeps a root directory for each process. chroot changes that for a shell and its children, so the process can no longer see anything outside the new root. Combined with the pseudo-filesystems `arch-chroot` mounts, that is enough to install packages and configure services for a system that is not booted yet.

</details>

### 6.2 Set the variables and the red prompt

**📍 Inside the chroot**

```bash
LOGIN=wil
TIMEZONE=UTC
export DEBIAN_FRONTEND=noninteractive
PS1='\[\e[01;31m\]chroot@\h\[\e[00m\]:\[\e[01;34m\]\w\[\e[00m\]\$ '
```

Replace `wil` with your own login if it differs. `DEBIAN_FRONTEND=noninteractive` stops package installs from opening dialog screens. The `PS1` line makes the prompt red and starts it with `chroot@`, so you can always tell this shell from the live one.

### 6.3 A word about editing

The minimal system has no editor, and we are not going to install one in it. nano lives on the live ISO, and the live ISO sees the chroot's files under `/mnt`. So whenever this section says to edit a file, you do it in a second tmux window:

1. Press `Ctrl-b` then `c` to open window 1. It is a plain live shell, as root.
2. Run `nano` on the path with `/mnt` in front. For example, the chroot's `/etc/hosts` is `/mnt/etc/hosts` in window 1.
3. Save with `Ctrl-o` then Enter, quit with `Ctrl-x`, and return with `Ctrl-b` then `0`.

You need this twice, in 6.4 and 6.6.

### 6.4 Locale

**📍 Inside the chroot (window 0)**

```bash
apt --yes install locales
```

**📍 Live ISO, as root (window 1)**

```bash
nano /mnt/etc/locale.gen
```

Find the line `# en_US.UTF-8 UTF-8` (`Ctrl-w` searches in nano) and remove the `# ` at the start so it reads:

```text
en_US.UTF-8 UTF-8
```

Save and quit, then go back to window 0.

**📍 Inside the chroot (window 0)**

```bash
locale-gen
```

### 6.5 Timezone

```bash
echo "$TIMEZONE" > /etc/timezone
ln --symbolic --force "/usr/share/zoneinfo/$TIMEZONE" /etc/localtime
```

Any name from `/usr/share/zoneinfo` works as `TIMEZONE`, for example `Europe/Paris`.

### 6.6 Hostname

```bash
echo "${LOGIN}42" > /etc/hostname
```

The subject wants your login followed by `42`. Now the hosts file. Switch to window 1 and open it (nano creates the file if it does not exist):

**📍 Live ISO, as root (window 1)**

```bash
nano /mnt/etc/hosts
```

The whole file should contain exactly this, with your own `42` hostname on the second line if your login is not `wil`:

```text
127.0.0.1 localhost
127.0.1.1 wil42
```

Save, quit and go back to window 0.

### 6.7 Disk unlock configuration

**📍 Inside the chroot (window 0)**

This step has to happen before the kernel goes in. The kernel's initramfs is generated at install time, and it only knows about your encrypted disk if `crypttab` is already there.

```bash
apt --yes install cryptsetup-initramfs lvm2
```

```bash
echo "sda5_crypt LABEL=cryptroot none luks,initramfs" > /etc/crypttab
```

<details>
<summary>🛡️ Understand it: initramfs and crypttab</summary>

At boot the kernel has to mount a root filesystem that sits inside an encrypted container, and it cannot do that alone. So GRUB loads a small filesystem image, the initramfs, into RAM next to the kernel. It carries `cryptsetup` and the LVM tools, asks for your passphrase, opens the container and activates the volume group, and only then does the real root get mounted.

`/etc/crypttab` tells the initramfs what to unlock. The line has four fields: the mapping name (`sda5_crypt`), the device to find (`LABEL=cryptroot`, the label we set when formatting), a key file (`none` means ask for a passphrase) and options (`luks` for the format, `initramfs` to include it in the early boot image). Debian builds the image with initramfs-tools and the `cryptsetup-initramfs` package, where Arch uses mkinitcpio hooks.

Read more: [Initramfs guide on the Gentoo wiki](https://wiki.gentoo.org/wiki/Initramfs/Guide).

</details>

### 6.8 SSH on port 4242

```bash
apt --yes install openssh-server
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
useradd --create-home --shell /bin/bash --groups sudo,user42 "$LOGIN"
```

Now set the passwords. Each command prompts twice:

```bash
passwd root
```

```bash
passwd "$LOGIN"
```

Pick something you will remember. These are temporary: when you add the password policy later, the subject requires changing every password, root included.

### 6.10 sudo

```bash
apt --yes install sudo
```

Your user is already in the `sudo` group, which is enough for sudo to work. Hardening its rules comes later.

### 6.11 Kernel and bootloader

```bash
apt --yes install grub-pc
apt --yes install linux-image-amd64
```

Installing the kernel generates the initramfs using the `crypttab` from 6.7, and it also brings AppArmor along, which the subject wants running at boot. Then install GRUB to the disk and generate its config:

```bash
grub-install --target=i386-pc /dev/sda
update-grub
```

Do not skip `update-grub`. It writes the config GRUB reads at boot and makes GRUB aware of the new kernel and initramfs.

<details>
<summary>🛡️ Understand it: GRUB</summary>

On a BIOS/MBR disk, `grub-install` puts GRUB's core image in the gap before the first partition, the space our 2048-sector offset left free. At boot the BIOS runs that image, which finds `/boot` on `sda1` and reads `grub.cfg` from there. The config lists the kernel and initramfs to load. `update-grub` regenerates `grub.cfg` from what is installed in `/boot`.

</details>

### 6.12 Network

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

### 6.13 Leave the chroot

```bash
exit
```

The red prompt disappears and you are back in the live shell. Make sure nano is closed in window 1.

## 7. Tear down and detach the ISO

**📍 Live ISO, as root (window 0)**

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

Each command undoes one layer of section 4 from the top down: filesystems, swap, volume group, LUKS. Skip a layer and the next one complains that the device is busy. `poweroff` ends your SSH session and shuts the VM down.

### 7.3 Detach the ISO and add the second port rule

**📍 Host, VirtualBox**

With the VM powered off, open Settings and make two changes:

| Where | What |
|---|---|
| Storage | Select the optical drive that holds the ISO, click the disc icon on the right and choose Remove Disk from Virtual Drive. |
| Network, Adapter 1, Advanced, Port Forwarding | Add the rule below. |

| Name | Protocol | Host IP | Host Port | Guest IP | Guest Port |
|---|---|---|---|---|---|
| `installed-ssh` | TCP | `127.0.0.1` | `2223` | leave empty | `4242` |

Leave the `live-ssh` rule where it is. If the ISO stays attached, the VM may boot into the live system again instead of your install.

## 8. First boot

### 8.1 Start the VM and unlock the disk

**📍 Host, VirtualBox window**

Start the VM. GRUB shows a menu; press Enter or wait. Then a prompt asks for the passphrase:

```text
Please unlock disk sda5_crypt:
```

Type the LUKS passphrase. Nothing is echoed, not even asterisks. After a moment you reach a login prompt with your hostname. Log in as your user with the password you set in 6.9.

If the passphrase is rejected, check your keyboard layout before you question your memory. The prompt is US layout.

<details>
<summary>Troubleshooting: the unlock prompt never appears or the VM boots the live ISO</summary>

If you land in the live system again, the ISO is still attached: power the VM off and repeat 7.3. If GRUB or the initramfs complains instead, the cause is almost always `crypttab` being wrong or missing when the kernel was installed. Follow the recipe in [section 10](#10-recovery-if-your-session-drops-or-something-breaks).

</details>

### 8.2 Check the system

**📍 Installed system, as your user**

No variables in this phase.

```bash
hostname
id
head -n 2 /etc/os-release
```

<details>
<summary>Expected output</summary>

```text
wil42
uid=1000(wil) gid=1001(wil) groups=1001(wil),27(sudo),1000(user42)
PRETTY_NAME="Debian GNU/Linux 13 (trixie)"
NAME="Debian GNU/Linux"
```

The group order and numbers in `id` can differ. What matters is that `sudo` and `user42` are both in the list.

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
ssh -p 2223 wil@127.0.0.1
```

Use your own login if it is not `wil`. Accept the fingerprint, enter your user's password and you are in on port 4242 through the forward. Now confirm that root cannot log in over SSH:

```bash
ssh -p 2223 root@127.0.0.1
```

<details>
<summary>Expected output</summary>

```text
root@127.0.0.1's password:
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
<summary>Expected lsblk, bonus layout (6 GB disk)</summary>

```text
NAME                   MAJ:MIN RM  SIZE RO TYPE  MOUNTPOINTS
sda                      8:0    0    6G  0 disk
├─sda1                   8:1    0  256M  0 part  /boot
├─sda2                   8:2    0    1K  0 part
└─sda5                   8:5    0  5.7G  0 part
  └─sda5_crypt         254:0    0  5.7G  0 crypt
    ├─LVMGroup-swap    254:1    0  256M  0 lvm   [SWAP]
    ├─LVMGroup-home    254:2    0  256M  0 lvm   /home
    ├─LVMGroup-var     254:3    0    1G  0 lvm   /var
    ├─LVMGroup-srv     254:4    0  128M  0 lvm   /srv
    ├─LVMGroup-tmp     254:5    0  256M  0 lvm   /tmp
    ├─LVMGroup-var--log 254:6   0  256M  0 lvm   /var/log
    └─LVMGroup-root    254:7    0  3.6G  0 lvm   /
```

`var--log` has two dashes because LVM doubles the dash in the name when it builds the device-mapper name. The subject's example shows the same.

</details>

If you installed from the live ISO's point of view an hour ago, you now have a machine that asks for a password before it even starts. That was the plan.

## 9. Signature and clone

Your submission includes a `signature.txt` with the SHA-1 hash of the VM's `.vdi` disk file. The hash is compared with your VM at the defense.

> [!CAUTION]
> Hash the `.vdi` only with the VM powered off, and never boot the original VM after that. Any boot writes to the disk, the hash changes, and a signature that does not match gives grade 0.
>
> The evaluator must work on a clone: Machine, Clone, **Full clone**, and at the Snapshots step choose **Current machine state** only. A linked clone is forbidden. According to the [VirtualBox manual](https://docs.oracle.com/en/virtualization/virtualbox/7.0/user/Introduction.html#clone), a linked clone made from the current state of a VM creates a new snapshot, and a detected snapshot gives grade 0.
>
> Tell your evaluator this before they start. They will not know unless you do.

By default the disk is at `VirtualBox VMs/born2beroot/born2beroot.vdi` inside your home folder (`%HOMEDRIVE%%HOMEPATH%` on Windows). Compute the hash for your system, then paste the result into `signature.txt`.

Linux:

```bash
cd "$HOME/VirtualBox VMs/born2beroot"
sha1sum born2beroot.vdi
```

macOS:

```bash
cd "$HOME/VirtualBox VMs/born2beroot"
shasum born2beroot.vdi
```

Windows (Command Prompt):

```bat
cd /d "%HOMEDRIVE%%HOMEPATH%\VirtualBox VMs\born2beroot"
certUtil -hashfile born2beroot.vdi sha1
```

## 10. Recovery: if your session drops or something breaks

<details>
<summary>If your session drops or something breaks</summary>

### Your SSH session dropped

Reconnect from the host, become root and reattach. Whatever was running in tmux, debootstrap included, kept going.

```bash
ssh -p 2222 user@127.0.0.1
```

```bash
sudo -i
tmux attach -t install
```

If `tmux ls` says there is no server, the live system was restarted. Everything in RAM is gone, but your disk is not. Do 3.2 to 3.5 again (the live ISO forgot `openssh-server`), then follow the next recipe.

### Re-enter the chroot from a fresh live ISO

1. Repeat the apt line from 4.3.
2. Paste the variables block for your layout from 4.0.
3. Open the LUKS container and activate the volume group (you type the passphrase):

```bash
cryptsetup open /dev/sda5 sda5_crypt
vgchange -ay "$VG"
```

4. Run the mount block from 4.7 again. It is safe on a disk that already has everything on it. The order is the same: root first, `/var` before `/var/log`.
5. Enter the chroot and re-paste the block from 6.2:

```bash
arch-chroot /mnt
```

### debootstrap died halfway

Unmount everything, then redo the filesystems from 4.6 (mkfs asks for confirmation on volumes that already hold a filesystem, answer `y`), mount again with 4.7 and rerun 5.1.

```bash
umount -R /mnt
```

### You typed the wrong passphrase or cannot unlock at boot

At the `cryptsetup open` prompt a wrong passphrase just prints an error. Run the command again. If the installed system will not unlock at boot, re-enter the chroot with the recipe above, check that `/etc/crypttab` contains the line from 6.7 and rebuild the initramfs:

```bash
update-initramfs -u
```

</details>

## 11. What's next

> [!IMPORTANT]
> The subject requires you to change all passwords on the machine once the password policy is in place, root included. The ones you set in 6.9 are placeholders.

What this guide left out, with where to start reading. No commands here, the manuals are the point.

- Firewall: UFW, with only port 4242 open and the firewall active at boot. `man ufw`.
- Password policy: expiry and warning days live in `login.defs` and `chage`; strength rules come from the pwquality PAM module. `man login.defs`, `man chage`, `man pwquality.conf`, `man pam_pwquality`.
- Hardened sudo: attempt limit, custom message, I/O logging, tty requirement and a restricted path. `man sudoers`, `man visudo`.
- Monitoring script: a bash script broadcasting system information to every terminal. `man wall`, `man bash`.
- Running it every 10 minutes: cron or systemd timers. `man crontab`, `man systemd.timer`.
- Bonus services: lighttpd, MariaDB and PHP for a WordPress site, plus a service of your own choice such as fail2ban. `man lighttpd`, `man mariadb`, `man fail2ban-client`. WordPress itself has no man page, its documentation is on its website.

<details>
<summary>Side note: this system has no man pages yet</summary>

The minimal system ships without the `man` command, so the pointers above will not work until you add it:

```bash
sudo apt install man-db
```

</details>
