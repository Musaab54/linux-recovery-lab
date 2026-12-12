# 01 - Fresh server with no network

**Category:** Networking / hypervisor
**Environment:** Ubuntu Server 26.04.1 LTS on VMware Workstation (Windows host), NAT networking
**Outcome:** Restored. Root cause was on the hypervisor side (missing VMnet8 NAT network), plus a guest netplan config with no DHCP.

## Symptom

Right after installing Ubuntu Server, the machine had no network:

```
$ ping -c 4 google.com
ping: google.com: Temporary failure in name resolution
```

The installer had also greyed out the "Enable Ubuntu Pro" option because it had no internet connection, which was the first hint that the problem started before the OS was even installed.

## Investigation

### 1. Check the interface state

```
$ ip a
2: ens33: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc pfifo_fast state DOWN
    link/ether 00:0c:29:fe:28:bc brd ff:ff:ff:ff:ff:ff
```

No IPv4 address, and `NO-CARRIER` / `state DOWN`. `NO-CARRIER` means the link layer sees no "cable", so this is not a DHCP or DNS problem yet. Something below the OS is disconnected.

### 2. Check the VM's network adapter in VMware

`VM > Settings > Network Adapter` already showed `Connected`, `Connect at power on` and `NAT`. So the adapter was configured correctly from the VM's point of view.

Running `sudo netplan apply` changed nothing; the interface stayed `DOWN`.

### 3. Replace the virtual adapter

Removed the network adapter and added a new one. The guest now saw a different interface name and MAC:

```
3: ens37: <NO-CARRIER,BROADCAST,MULTICAST,UP> ... state DOWN
    link/ether 00:0c:29:fe:28:c6
```

and netplan failed:

```
$ sudo netplan apply
Cannot find unique matching interface for ens33
```

Two findings from this step:

- The interface was **still** `NO-CARRIER`, even with a brand-new adapter and a full power-off/power-on. This ruled out the guest OS and the individual adapter.
- The installer-generated netplan config was tied to the old MAC address and **had no `dhcp4` at all**, because the installer ran without network:

```
$ sudo cat /etc/netplan/00-installer-config.yaml
network:
  ethernets:
    ens33:
      match:
        macaddress: 00:0c:29:fe:28:bc
      set-name: ens33
  version: 2
```

Even with a working link, this server would never have requested an IP.

### 4. Check the host's VMware services

In `services.msc` on the Windows host:

- `VMware NAT Service` failed to start: `Error 1067: The process terminated unexpectedly.`
- `VMware DHCP Service` started and immediately stopped.

### 5. Check VMware's virtual networks

`Edit > Virtual Network Editor` listed only one network:

```
VMnet0   Custom   Host-only   192.168.176.0
```

`VMnet8`, the network that VMware's NAT mode actually uses, did not exist. The NAT service crashed because it had no NAT network to serve, and every VM set to "NAT" was effectively plugged into nothing. That explains the `NO-CARRIER`.

## Root cause

1. **Host:** VMware's virtual network configuration was broken: `VMnet8` (NAT) and `VMnet1` (host-only) were missing, so the NAT service could not start and NAT-mode VMs had no link.
2. **Guest:** Because the OS was installed while offline, the installer wrote a netplan config without DHCP, pinned to the original adapter's MAC address.

## Fix

**Host side:** `Edit > Virtual Network Editor > Change Settings > Restore Defaults`, run with VMware opened as administrator. After the reset:

```
VMnet0   Bridged     Auto-bridging
VMnet1   Host-only   192.168.116.0   DHCP enabled
VMnet8   NAT         192.168.113.0   DHCP enabled
```

**Guest side:** replaced the installer config with a DHCP config for the current interface:

```
sudo rm /etc/netplan/00-installer-config.yaml
sudo netplan set ethernets.ens37.dhcp4=true
sudo netplan get
```

then rebooted.

## Verification

- `ip a` showed `ens37` as `state UP` with an address in `192.168.113.0/24`.
- `ping -c 3 google.com` succeeded, so DNS and outbound routing worked.
- SSH from the Windows host to the server worked (`ssh musaab@192.168.113.x`), confirming host-to-guest connectivity over the NAT network.

## Lessons

- `NO-CARRIER` points below the OS. Fixing DHCP or DNS inside the guest is pointless until the link is up.
- Swapping in a new virtual adapter is a quick way to isolate the problem: if a fresh adapter has the same symptom, the guest is not at fault.
- An OS installed offline can carry a hidden second problem. Here, fixing only the host would still have left the server without an IP, because the netplan config had no DHCP.
- Check the actual service status on the host (`Error 1067`) instead of assuming the hypervisor's networking is fine.
