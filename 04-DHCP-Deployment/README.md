# 04 — DHCP Deployment

## Objective

Configure Windows Server DHCP to provide IPv4 configuration to the lab client automatically.

## Environment

| Setting | Value |
|---|---|
| DHCP server | Windows Server 2019 / `192.168.10.10` |
| Scope network | `192.168.10.0/24` |
| Address pool | `192.168.10.100–192.168.10.199` |
| Exclusion | `192.168.10.100` |
| Lease duration | 8 days |
| DNS server option | `192.168.10.10` |
| DNS domain option | `My1stdomain.local` |
| Observed CLIENT01 lease | `192.168.10.102` |

## Implementation completed

1. Installed the DHCP Server role.
2. Authorized the DHCP server in Active Directory.
3. Created a scope for `192.168.10.0/24`.
4. Configured the address pool from `192.168.10.100` through `192.168.10.199`.
5. Configured an exclusion for `192.168.10.100`.
6. Set the lease duration to 8 days.
7. Configured the DNS domain name as `My1stdomain.local`.
8. Configured the DNS server option as `192.168.10.10`.
9. Verified that CLIENT01 obtained the observed lease `192.168.10.102`.

## Why exclude an address?

An exclusion prevents DHCP from leasing a specified address within the scope. In this lab, `192.168.10.100` was excluded from dynamic allocation. This leaves that address available for a deliberately managed static assignment if needed. The exclusion itself does not assign the address to a device.

## Verification

The recorded client lease showed:

- IPv4 address: `192.168.10.102`
- DNS suffix: `My1stdomain.local`
- Lease duration: configured for 8 days

For a fresh evidence capture, use `ipconfig /all` on CLIENT01 and verify the active scope and lease in the DHCP management console.

## Troubleshooting and validation

When rechecking this stage, verify:

- DHCP server authorization and service state.
- Scope activation and correct interface binding.
- Client adapter is connected to the intended lab network.
- No competing DHCP service is active on the same segment.
- DHCP options point clients to the correct DNS server.

## Evidence

Add sanitized screenshots of the DHCP scope, options, and client lease under `../Evidence/`.

## Status

**DHCP scope configured and client lease observed. Re-capture current evidence when revisiting the lab.**
