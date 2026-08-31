# VirtualBox Lab Network Design

## Purpose

This document defines the virtual network required by the SysAdmin Home Lab before the virtual machines are created. The lab must remain isolated from the home network while still allowing the administrator to test connectivity between the systems.

## Network Plan

| Setting | Value |
| --- | --- |
| Virtual network | Dedicated VirtualBox Host-Only network, for example `vboxnet0` |
| IPv4 network | `192.168.50.0/24` |
| Network mask | `255.255.255.0` |
| Windows Server | `192.168.50.10` |
| Ubuntu Server | `192.168.50.20` |
| Windows Client | DHCP reservation or dynamic DHCP address |
| Host virtual adapter | `192.168.50.1` |
| Active Directory DNS | `192.168.50.10` |
| VirtualBox DHCP | Disabled on the lab network |

The `192.168.50.1` host address is not an Internet gateway. It provides host access to the isolated lab through the VirtualBox Host-Only adapter. Internet access is not required for the core lab.

## Isolation Decision

The three virtual machines should use the dedicated Host-Only network only. Do not bridge this network to the physical home LAN. VirtualBox DHCP must be disabled because Windows Server will later provide the authoritative DHCP service for the lab segment.

If Internet access is needed for Ubuntu updates, add a second temporary network adapter connected to VirtualBox NAT. Keep the Host-Only adapter for lab traffic and remove or disconnect the temporary adapter after updates. Do not add a second DHCP server to the lab segment.

## VirtualBox Preparation Checklist

1. Open **Tools > Network Manager** in VirtualBox.
2. Create or select a Host-Only network such as `vboxnet0`.
3. Configure the IPv4 network as `192.168.50.0/24`.
4. Set the subnet to `192.168.50.0` and the mask to `255.255.255.0`.
5. Set the host adapter address to `192.168.50.1`.
6. Disable the VirtualBox DHCP server for this network.
7. Connect every lab VM to the same Host-Only network using **Settings > Network > Adapter 1**.
8. Record a screenshot of the final virtual network settings in `screenshots/` without exposing unrelated host information.

The equivalent administrative commands on Windows are:

```powershell
VBoxManage list hostonlyifs
VBoxManage hostonlyif ipconfig "VirtualBox Host-Only Ethernet Adapter" --ip 192.168.50.1 --netmask 255.255.255.0
VBoxManage dhcpserver modify --interface="VirtualBox Host-Only Ethernet Adapter" --disable
```

Run these commands in an administrator PowerShell window and replace the interface name with the exact value returned by `VBoxManage list hostonlyifs`. `VBoxManage` is VirtualBox's command-line management tool; `hostonlyif ipconfig` configures the host adapter and `dhcpserver modify --disable` prevents VirtualBox from assigning leases.

## Validation

### Host Adapter Status

Validated on 2026-08-28 with `VBoxManage list hostonlyifs`:

- Host-only adapter: `VirtualBox Host-Only Ethernet Adapter`
- Host address: `192.168.50.1`
- Network mask: `255.255.255.0`
- VirtualBox DHCP: disabled

The complete lab network remains pending until the virtual machines are attached and connectivity has been tested.

Before installing Active Directory, validate the virtual network in this order:

1. Confirm that all VM network adapters use the same Host-Only network name.
2. Assign the Windows Server temporary static address `192.168.50.10/24`.
3. Confirm that the Windows Server can reach `192.168.50.1` only when the host adapter is enabled.
4. Configure the Ubuntu Server with `192.168.50.20/24` and test reachability to `192.168.50.10`.
5. Start the Windows Client with DHCP enabled and confirm that it receives an address in `192.168.50.0/24` only after the Windows DHCP role is installed.
6. Confirm that VirtualBox is not offering a competing DHCP lease.

Useful checks include `ipconfig /all` and `ping` on Windows, and `ip address`, `ip route`, and `ping` on Ubuntu. A successful ping proves basic IP reachability only; it does not prove that DNS, SMB, LDAP, or Kerberos are correctly configured.

## Common Problems

- **No connectivity:** the VMs may be attached to different virtual networks, or a firewall may block ICMP.
- **Unexpected DHCP address:** VirtualBox DHCP may still be enabled, or another DHCP server may be connected to the segment.
- **Duplicate IP address:** a static address may already be in use; inspect leases and verify each VM configuration.
- **Internet works when it should not:** an adapter may be bridged or connected to NAT; inspect every VM network adapter.
- **Host cannot reach the lab:** the VirtualBox Host-Only adapter may be disabled or have an address outside the subnet.

## Security Notes

The lab network should never be bridged to a production or home network containing personal devices. Test credentials are acceptable only inside the isolated lab and must not be committed to Git. The future domain controller should use the lab DNS server, not a public DNS server, for domain name resolution.

## Interview Takeaway

I can explain that I designed an isolated virtual network, avoided competing DHCP services, separated internal lab traffic from optional Internet access, and validated connectivity before installing higher-level services. This demonstrates an understanding of dependency order: network first, then DNS and Active Directory, then domain clients and policies.