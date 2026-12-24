# 03 — Windows Client Integration

## Objective

Prepare a Windows 11 workstation and join it to the Active Directory domain `My1stdomain.local`.

## Environment

| Component | Configuration |
|---|---|
| Client VM | Windows 11 Pro |
| Computer name | `CLIENT01` |
| Domain | `My1stdomain.local` |
| Domain controller / DNS | `192.168.10.10` |
| Addressing | DHCP after DHCP deployment |

## Implementation completed

- Deployed the Windows 11 Pro client VM.
- Configured the client to use the lab's virtual network.
- Configured the client's DNS server as `192.168.10.10`.
- Joined CLIENT01 to `My1stdomain.local`.
- Confirmed the computer object appeared in Active Directory.
- Later moved CLIENT01 into the `WORKSTATION OU` nested under `Lab OU`.

## Domain-join dependency

A domain client must be able to communicate with the domain controller and use the domain's DNS service to locate required Active Directory records. General internet connectivity alone does not prove that domain discovery will work.

## Troubleshooting record

The first domain-join attempt did not succeed. Investigation identified a mismatch in the client's virtual network arrangement and DNS configuration. The client was moved to the host-only lab network and configured to use the domain controller at `192.168.10.10` for DNS. The domain join then succeeded.

This is an important troubleshooting lesson: check the client IP configuration, DNS server, name resolution, and reachability before repeatedly retrying a domain join.

## Verification checklist

- [x] CLIENT01 joined to `My1stdomain.local`.
- [x] Computer object visible in Active Directory.
- [x] Computer object moved into the intended workstation OU.
- [ ] Capture current `ipconfig /all` output.
- [ ] Capture a domain sign-in verification, with personal details sanitized.
- [ ] Capture a successful domain-controller discovery check.

## Evidence

Add reviewed screenshots under `../Evidence/`. Remove usernames, email addresses, machine identifiers, and other details that should not be public.

## Status

**Domain join completed. Additional repeatable verification evidence remains to be collected.**
