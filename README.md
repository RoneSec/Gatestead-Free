# Gatestead Free

Gatestead is an MCP gateway: it sits between your AI agents and the MCP servers
they use, so you decide which tools each person and agent may reach, approve the
risky calls, and keep a record of everything.

**Gatestead Free** is the free edition, shipped as a ready-to-run appliance: a
bootable disk image you run as a virtual machine or on a dedicated box. It has
everything in Gatestead **except** single sign-on (an identity provider) and the
Gatestead Sandbox, which runs MCP servers in isolation. Those are in
[Gatestead Enterprise](https://github.com/RoneSec/Gatestead).

Gatestead Free is free to use, anywhere, at work included. You may not resell it
or pass copies on — send people here to download it. It is not open source. See
the [license](LICENSE).

## Download

> **The first release is on its way.** Downloads will appear on the
> [Releases page](https://github.com/RoneSec/Gatestead-Free/releases) shortly.

Each release has:

| File | What it is |
| --- | --- |
| `gatestead-free-<version>-amd64.qcow2` | the disk image in qcow2 form, for Proxmox, libvirt/KVM and QEMU |
| `gatestead-free-<version>-amd64.img` | the same image as a raw disk, for writing to a real disk or USB stick |
| `gatestead-free-<version>-packages.tsv` | every package in the image, with its version |
| `gatestead-free-<version>-licenses.tar.gz` | the license texts: this license, the third-party notices, and every Debian package's copyright file |
| `gatestead-free-<version>-sources.tar` | the source code of the open-source packages in the image, provided as their licenses require |
| `SHA256SUMS-free-<version>` | checksums for the files above |

Check what you downloaded:

```sh
sha256sum -c SHA256SUMS-free-<version>
```

Keep the `sources.tar` with any copy of the image you pass on, as the open-source
licenses require.

## Run it

**As a virtual machine (recommended).** Create a VM with at least 2 CPUs, 2 GB of
RAM and the qcow2 as its disk. BIOS (SeaBIOS) boot, one network card. On Proxmox,
import the qcow2 as the VM's disk; on libvirt/QEMU, point the domain at it.

**On a dedicated machine.** Write the raw image to the disk you will boot from
(this erases that disk):

```sh
sudo dd if=gatestead-free-<version>-amd64.img of=/dev/sdX bs=16M status=progress conv=fsync
```

## First boot

On first boot, press Enter at the console you are using (the screen or the serial
port) to start setup there. It walks you through the machine:

1. **Host name**, for example `gatestead` or `gatestead.example.com`.
2. **Network** — DHCP, or a fixed IP address, netmask, gateway and DNS servers.
3. **Clock** — the time zone, and whether to keep time from the network.
4. **License** — read it and accept to go on.

It then hands off to the Gatestead setup walkthrough (what it is for, its address
and the first administrator), and starts Gatestead. When it finishes, open the
web console at the address it shows and sign in as that administrator. From there
you manage everything — the base system has no login you use day to day.

To change the host name, network or clock later, note that the base system has no
everyday login, so use the machine's own console: reboot into the GRUB menu, press
`e`, add `init=/bin/bash` to the `linux` line and boot with Ctrl-X. Then remount
the disk read-write and run the network tool:

```sh
mount -o remount,rw /
/usr/local/sbin/gatestead-appliance network
```

## License, privacy and security

- [LICENSE](LICENSE) — run anywhere, no resale; not open source.
- [NOTICES.md](NOTICES.md) — Gatestead and the third-party software in the image.
- [PRIVACY.md](PRIVACY.md) — Gatestead runs on your systems and sends RoneSec no usage data.
- [SECURITY.md](SECURITY.md) — how to report a vulnerability.
