# Godwill Iroh

I'm studying Information Technology at Thomas Edison State University. My projects explore how small IT teams can keep services available, protect records, and turn everyday events into useful data.

## RFID attendance | Team prototype

A bus scan and a school entrance scan answer different questions. Our team designed a Python application that records each checkpoint separately. My contributions included system architecture, diagrams, and experimental documentation.

```mermaid
flowchart TD
    A[RFID reader] --> B[Python serial input]
    B --> C{Known tag?}
    C -->|Yes| D[Record checkpoint in SQLite]
    C -->|No| E[Flag for review]
    D --> F[Tkinter dashboard]
    D --> G[CSV export]
```

**Data analysis example** · This standalone Python example uses fictional scans from one morning. It identifies boarding records that need follow-up. A missing scan alone cannot establish a student's location.

```python
scans = [("demo-1", "board"), ("demo-2", "board"), ("demo-1", "enter")]
boarded = {tag for tag, event in scans if event == "board"}
entered = {tag for tag, event in scans if event == "enter"}
print(sorted(boarded - entered))  # ['demo-2']
```

## Windows Server 2022 | Two-office design

I proposed one Active Directory forest and domain with a Hyper-V host at each office. Local authentication, DNS and DHCP reduce dependence on the connection between offices. The plan separates replication from backup recovery so administrators can address accidental deletions as well as outages.

| Proposed validation | What to check |
| --- | --- |
| Simulate a link outage in a lab | Can a client renew its lease, resolve local names and sign in? |
| Test file permissions | Can a project member edit a file while an unrelated user is denied access? |
| Restore a test folder | Do the files and original permissions match the backup? |

## Other design work

- **Medical courier storage** · Compared two-way mirroring and parity for shared files and explored how VHDX and iSCSI fit into a virtualized storage plan.
- **Courier website** · Developed a website mockup for the Healing Hands Medical Courier concept.
- **Conveyor flow** · Documented how mixed-size packages can catch at a transfer point. Proposed a redesign for engineering and safety review. A future evaluation would compare jams per 1,000 packages and manual interventions under similar loads.

## Hardware and business projects

- **Shared desktop build** · Planned a workstation for two users and documented the parts and upgrade options.
- **VendoMora** · Designed marketplace branding and a flyer with a QR code connecting print materials to the online storefront.
- **GraceNova Global** · Prepared a family business plan exploring digital products and services.

## Earlier programming projects

[Git Guessing Game](https://github.com/gwpeace/Git-GuessingGame-Projects) · [CS50 Pong](https://github.com/gwpeace/CS50Pong)
