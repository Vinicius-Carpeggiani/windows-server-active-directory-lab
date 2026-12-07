# osTicket – Ticket Management and Incident Resolution

## Objective

Demonstrate a basic IT Help Desk workflow using osTicket, including ticket creation, classification, prioritization, assignment, technical investigation, documentation, user communication, and resolution.

## Environment

- **Ticketing System:** osTicket 1.18.4
- **Operating System:** Ubuntu Server 24.04.5 LTS
- **Web Server:** Apache
- **Database:** MariaDB
- **Organization:** Northstar (fictional company)
- **Support Department:** IT Support
- **Agent:** IT Administrator

## Implementation

A simulated incident based on a previously completed Windows Server and Active Directory lab was submitted through the osTicket user portal.

### Incident: DNS Resolution Failure

- **Ticket Number:** 823920
- **Requester:** Alex Morgan
- **Help Topic:** Technical Issue / Network
- **Priority:** High
- **SLA Plan:** High SLA
- **Assigned Agent:** IT Administrator
- **Department:** IT Support

### Investigation

The workstation was configured with an incorrect DNS server address (`192.168.50.99`).

The correct internal DNS server was `192.168.50.10` (`WS2022-DC01`).

This configuration prevented the workstation from resolving internal domain names.

### Resolution

The DNS configuration was restored to the correct internal DNS server (`192.168.50.10`).

The DNS cache was cleared using `ipconfig /flushdns`.

Validation included:

- Successful internal domain name resolution.
- Successful DNS queries to the domain controller.
- Successful connectivity test to the SMB service (TCP port 445).

### Documentation and Communication

- Recorded the initial investigation as an internal note.
- Documented the technical resolution in a second internal note.
- Prepared a response informing the requester that the issue had been resolved.
- Updated the ticket status to **Resolved**.

## Validation

The ticket history was reviewed to verify that:

- The ticket was assigned to the IT Support department and the IT Administrator agent.
- Priority and SLA settings were applied.
- Internal investigation and resolution notes were recorded.
- The requester communication was registered.
- The ticket appeared under the Closed Tickets view after being marked as Resolved.

## Results

Successfully completed a simulated Help Desk incident lifecycle using osTicket.

The exercise demonstrated practical understanding of:

- Ticket creation and classification.
- Incident prioritization and SLA management.
- Ticket assignment and ownership.
- Technical troubleshooting documentation.
- Internal notes and requester communication.
- Ticket status management and resolution.

**Note:** This was a simulated support scenario based on a personal Windows Server and Active Directory lab. External email delivery was not validated.
