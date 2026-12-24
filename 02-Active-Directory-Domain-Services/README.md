# 02 — Active Directory Domain Services

## Objective

Prepare Windows Server 2019 and promote it to an Active Directory Domain Services (AD DS) Domain Controller for the lab domain.

## Environment

| Setting | Value |
|---|---|
| Operating system | Windows Server 2019 |
| Server hostname | `WIN-R43QGAF7OHS` |
| Static IPv4 address | `192.168.10.10` |
| Domain | `My1stdomain.local` |
| DNS server for the domain | `192.168.10.10` |

## Implementation completed

1. Configured the server hostname.
2. Assigned the server a static IPv4 address of `192.168.10.10`.
3. Installed the Active Directory Domain Services role.
4. Promoted the server to a Domain Controller.
5. Created the forest/domain `My1stdomain.local`.

## Why a Domain Controller matters

A Domain Controller hosts AD DS and provides centralized identity and directory services for domain-joined systems. Domain clients use DNS to locate domain services, including records used to discover domain controllers.

The server's DNS configuration is therefore a foundational dependency for domain operations. In this lab, the server itself is the DNS server for the domain.

## Verification to retain

The deployment was completed in the lab. For a reproducible evidence record, capture sanitized results from checks such as:

- Server Manager showing AD DS installed.
- Active Directory Users and Computers showing the domain.
- `ipconfig /all` showing the server's intended address and DNS configuration.
- `nslookup` for the domain and domain controller.
- `dcdiag` results, with any warnings or failures investigated rather than hidden.

## Troubleshooting notes

During later client integration, DNS and network-adapter configuration were important to successful domain joining. The client initially used a different virtual network arrangement; aligning it with the lab network and pointing its DNS configuration to `192.168.10.10` resolved the domain-join path.

## Evidence

Add reviewed, sanitized screenshots and command output under `../Evidence/`. Do not include credentials, recovery keys, or sensitive identifiers.

## Status

**Deployment completed; expanded health-check evidence can be added as it is revalidated.**
