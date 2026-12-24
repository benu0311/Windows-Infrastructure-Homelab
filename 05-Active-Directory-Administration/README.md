# 05 — Active Directory Administration

## Objective

Organize directory objects and practice foundational identity and group administration in Active Directory Users and Computers.

## Domain

`My1stdomain.local`

## Organizational structure created

The following OU structure and objects summarize the recorded lab work:

```text
My1stdomain.local
└── Lab OU
    ├── WORKSTATION OU
    │   └── CLIENT01
    ├── User OU
    │   └── Daniel
    └── Group OU
        └── Security group created in the lab
            └── Daniel (member)
```

Capture the current directory tree to confirm exact nesting and object names before treating this as a definitive exported directory structure.

## Implementation completed

- Created `Lab OU`.
- Created `WORKSTATION OU` beneath `Lab OU`.
- Moved the CLIENT01 computer object into `WORKSTATION OU`.
- Created a `User OU`.
- Created the user account `Daniel`.
- Created a `Group OU`.
- Created a security group in the group administration structure.
- Added Daniel to the security group.
- Reviewed the Object tab and the Protect object from accidental deletion setting for the relevant OU objects; protection was confirmed enabled during the lab review.

## Concepts practiced

### Organizational Units

An OU is a directory container used to organize objects and provide a scope for delegated administration and Group Policy application. OU structure should reflect administrative needs, not simply mirror every department or team without a reason.

### User accounts and security groups

A user account represents an identity. A security group represents a collection of security principals that can be assigned permissions. Adding a user to a group allows permissions to be managed through group membership rather than assigning the same permissions individually to every user.

### Accidental-deletion protection

Protecting an OU from accidental deletion helps prevent unintended removal of directory containers. It is an administrative safeguard, not a substitute for backups or proper change control.

## Verification to capture

- [x] OUs created.
- [x] CLIENT01 moved to the workstation OU.
- [x] Daniel user account created.
- [x] Security group created.
- [x] Daniel added to the security group.
- [x] Accidental-deletion protection checked and enabled during review.
- [ ] Capture the current OU tree and exact security-group name.
- [ ] Verify Daniel's group membership in the group Members tab.
- [ ] Record the group's scope and type after inspecting its properties.
- [ ] Verify the OU distinguished names from the current directory state.

## Evidence

Add sanitized screenshots under `../Evidence/`. Do not expose passwords, recovery codes, real personal information, or unnecessary account details.

## Status

**Initial OU, user, and security-group exercises completed. Further verification and documentation are ongoing.**
