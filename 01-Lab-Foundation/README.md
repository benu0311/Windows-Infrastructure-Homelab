# 01 — Lab Foundation

## Objective

Create a controlled virtual environment in which Windows Server and Windows client administration can be practiced without changing a production network.

## Environment

- Host platform: Windows
- Hypervisor: Oracle VirtualBox 7.2.14
- Server VM: Windows Server 2019, 4 GB RAM, 1 virtual CPU
- Client VM: Windows 11 Pro, 4 GB RAM, 2 virtual CPUs
- Virtual networking: VirtualBox Host-Only Adapter

## Lab roles

| Virtual machine | Role |
|---|---|
| Windows Server 2019 | Server platform; later configured as the domain controller and DHCP/DNS server |
| CLIENT01 | Windows 11 domain client |

## Implementation notes

- Created the Windows Server 2019 virtual machine.
- Created the Windows 11 Pro client virtual machine.
- Configured virtual network adapters for an isolated host-only lab.
- Disabled the old VirtualBox DHCP service when moving toward the lab's manually managed addressing and Windows DHCP service.

## Addressing notes

The server was later configured with static address `192.168.10.10`. The lab DHCP scope was created on `192.168.10.0/24`.

The VirtualBox host-only adapter was also recorded as `192.168.56.1/24` during setup. Because these are different subnets, confirm the current VirtualBox host-only adapter and guest adapter settings before publishing a final interface-level topology or claiming host-to-guest connectivity across those addresses. Do not silently assume they are the same subnet.

## Verification checklist

- [x] Server VM created.
- [x] Windows client VM created.
- [x] Host-only networking selected for the lab.
- [ ] Capture current VirtualBox network adapter settings.
- [ ] Confirm host-to-guest reachability using the intended addressing design.
- [ ] Add a current, sanitized topology screenshot.

## Evidence

Place reviewed screenshots in `../Evidence/` and link them here. No screenshots are claimed as attached yet.

## Lessons learned

A virtual lab should have a clearly understood network boundary and addressing plan. Hypervisor-level networking and guest operating-system addressing are separate configuration layers; both must be checked when diagnosing connectivity.
