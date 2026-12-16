# Fortinet Lab 1: FortiGate-VM as the Gateway of a LAN

[Series index](../../README.md) · [Fortinet labs](../README.md)

📝 LinkedIn article: [FR](#) · [EN](#)

| File | Content |
|---|---|
| `configs/fortigate-lan-gateway.txt` | CLI equivalent of the GUI configuration (interface, DHCP, policy) |
| `images/` | Screenshots |

**Level:** Beginner → Intermediate
**Tools:** VMware Workstation Pro, FortiGate-VM 7.6.9 (evaluation license), Ubuntu Server 26.04.1 LTS
**Objective:** Install a FortiGate virtual firewall, activate its free evaluation license, then make it the gateway of a small LAN: DHCP, a firewall policy with NAT, and traffic logs as proof.
**Estimated time:** 3–4 hours

---

## 1. Target topology

```
 Internet ── VMware NAT (VMnet8) ── [port1 WAN] FortiGate [port2 LAN] ── LAN Segment "LAN-FW" ── client-lan
                192.168.121.0/24    192.168.121.129      192.168.10.1/24                         192.168.10.101 (DHCP)
```

| Item | Value |
|---|---|
| `port1` (WAN) | DHCP from VMware NAT (here `192.168.121.129`) |
| `port2` (LAN) | `192.168.10.1/24` |
| LAN DHCP range | `192.168.10.100` – `192.168.10.200` |
| Client | Ubuntu Server VM, NIC on the LAN Segment `LAN-FW` |

---

## 2. Getting the FortiGate-VM

1. Create a free **FortiCloud / FortiCare** account.
2. *Support → Downloads → **VM Images*** (not *Firmware Images*, which requires a support contract) → FortiGate → platform **VMware ESXi** → version 7.6.9.
3. Unzip the package. You need `FortiGate-VM64.ovf` (with `fortios.vmdk` and `datadrive.vmdk` next to it).
4. In VMware Workstation: *File → Open*, select `FortiGate-VM64.ovf`, name the VM `fortigate-lab`.
5. Network adapters: **Adapter 1 = NAT**, **Adapter 2 = LAN Segment `LAN-FW`**.

> **Pitfall: do not use VirtualBox.** The FortiGate-VM gets an invalid serial number (`FGVMEV0000000000`) there, and the license download fails with *"Invalid serial number"*. In VMware the serial is generated correctly.

## 3. First access and license

On the console, log in as `admin` with an empty password. **Typing passwords on the console is unreliable** (it receives US QWERTY key positions, so an AZERTY keyboard produces different characters). Do the first password change in the **web interface** instead.

Find the VM's address:

```
get system interface physical
```

It lists the interfaces with their current IP. Open `https://<port1 address>` (explicit `https://`) in a browser. If the page times out, check that the Windows adapter **VMware Network Adapter VMnet8** is *Enabled*.

Activate the free license: *Dashboard → Virtual Machine widget → Evaluation License*, sign in with the FortiCare account. The VM reboots by itself. You should then see a real serial number (`FGVMEVxxxxxxxx`) and the status *Valid*.

```
get system status
```

Displays version, serial number, license status and system time (the FortiGate default timezone is US Pacific).

| Evaluation license limits | |
|---|---|
| Resources | 1 vCPU, 2 GB RAM |
| Network | max 3 interfaces, 3 firewall policies, 3 routes |
| Support / subscriptions | none |

> Keep this licensed VM: there is one free evaluation per FortiCare account. Take a VMware snapshot (`licence-ok`) before changing anything.

## 4. Configure the LAN interface and DHCP

*Network → Interfaces → port2*:

| Field | Value | Why |
|---|---|---|
| Role | LAN | Marks the internal side |
| Addressing mode | Manual | Fixed address |
| IP/Netmask | `192.168.10.1/255.255.255.0` | Gateway of the LAN |
| Administrative Access | PING only | The LAN can ping the firewall but not open its admin page |
| DHCP Server | Enabled, `192.168.10.100`–`192.168.10.200` | Hands out addresses to clients |

![Interfaces](./images/interfaces.png)

Check the result in the CLI:

```
show system interface port2
show system dhcp server
```

`show system interface port2` prints the stored configuration of `port2` (IP, role, allowed access). `show system dhcp server` prints the DHCP servers: the one on `fortilink` exists by default and can be ignored; the one on `port2` is yours.

## 5. Create the firewall policy

*Policy & Objects → Firewall Policy → Create New*:

| Field | Value |
|---|---|
| Name | `LAN-vers-Internet` |
| Incoming / Outgoing interface | `port2` → `port1` |
| Source / Destination / Service | `all` / `all` / `ALL` |
| Schedule / Action | `always` / ACCEPT |
| NAT | On, *Use Outgoing Interface Address* |
| Logging | *Log allowed traffic → All sessions* |
| Security profiles | none (subscriptions are not included in the evaluation) |

![Policy](./images/policy.png)
![NAT](./images/policy-nat.png)

Unlike a Cisco ACL (see [lab 03](../../03-access-list)), a FortiGate policy is **stateful**: reply traffic is allowed automatically, and **NAT** replaces the client's private address with `port1`'s address, as a home router does.

## 6. The client VM

Create an Ubuntu Server VM in VMware with its NIC on the LAN Segment `LAN-FW`, keep the network on DHCP during installation (the installer already shows an address from the FortiGate's pool).

![Installer](./images/client-installer-dhcp.png)

Tests inside the client:

```
ip -4 address show ens33
ping -c 3 192.168.10.1
ping -c 3 8.8.8.8
ping -c 3 google.com
ip route show
resolvectl status | grep -i "dns server"
```

In order: shows the IPv4 address (expect `192.168.10.1xx`); pings the FortiGate (LAN link); pings an Internet address (policy + NAT); pings a name (DNS); shows the default route (expect `default via 192.168.10.1`); shows the DNS server relayed by the FortiGate.

![Tests](./images/client-tests.png)
![Route and DNS](./images/client-route-dns.png)

The `ttl=255` of the firewall versus `ttl=127` for the Internet address shows the packet crossed one extra router.

## 7. Proof: the traffic logs

*Log & Report → Forward Traffic* (source **Disk** or **Memory**, time range *Last 1 hour*). On a fresh VM the page can look empty if it points at an empty source or too short a time range.

![Forward traffic](./images/forward-traffic-memory.png)

The same data in the CLI:

```
show log memory setting
execute log filter category 0
execute log filter device memory
execute log display
```

Shows whether memory logging is enabled; selects traffic logs (category 0); reads them from memory (use `disk` for the disk); prints the first lines. Look for `srcintf="port2"`, `dstintf="port1"`, `policyname="LAN-vers-Internet"`, `action="accept"` and `trandisp="snat" transip=192.168.121.129` (the NAT).

Live sessions:

```
diagnose sys session filter src 192.168.10.101
diagnose sys session list
diagnose sys session filter clear
```

Limits the view to the client, lists active sessions (look for `policy_id=1` and the NAT part), then clears the filter. Run the list **during** a long ping: ICMP sessions vanish in seconds.

> Avoid **Capture packets** in the policy: it stores packet content on the VM's disk and fills it quickly.

## 8. Pitfalls summary

| Symptom | Cause | Fix |
|---|---|---|
| `Invalid serial number` on license | VirtualBox gives serial `FGVMEV0000000000` | Use VMware Workstation |
| Firmware Images shows "no support contract" | Wrong download section | Use **VM Images** |
| Password accepted on console but refused in browser | Console reads US QWERTY positions | Set the password in the browser |
| `ERR_CONNECTION_TIMED_OUT` | VMnet8 adapter disabled in Windows | Enable it; use `https://` |
| `Attribute 'vdom' MUST be set` after `edit port` | Typo created an invalid interface entry | Use the exact name `port1` / `port2` |
| Forward Traffic looks empty | Wrong log source or time range | Switch Disk/Memory, widen range |

## 9. Security notes

- Never paste real passwords or screenshots showing them; change any exposed one.
- `allowaccess` on `port2` is `ping` only: the LAN cannot reach the admin interface.

## Next lab

Fortinet Lab 2: reproduce the ACL scenario of lab 03 with stateful policies (allow only HTTP from the guest network, deny the rest).
