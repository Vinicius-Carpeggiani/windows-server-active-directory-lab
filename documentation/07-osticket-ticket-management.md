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

Two simulated incidents based on previously completed Windows Server and Active Directory lab exercises were submitted and managed through the osTicket user portal.

### Incident 1: DNS Resolution Failure

- **Ticket Number:** 823920
- **Requester:** Alex Morgan
- **Help Topic:** Technical Issue / Network
- **Priority:** High
- **SLA Plan:** High SLA
- **Assigned Agent:** IT Administrator
- **Department:** IT Support

#### Investigation

The workstation was configured with an incorrect DNS server address (`192.168.50.99`).

The correct internal DNS server was `192.168.50.10` (`WS2022-DC01`).

This configuration prevented the workstation from resolving internal domain names.

#### Resolution

The DNS configuration was restored to the correct internal DNS server (`192.168.50.10`).

The DNS cache was cleared using `ipconfig /flushdns`.

Validation included:

- Successful internal domain name resolution.
- Successful DNS queries to the domain controller.
- Successful connectivity test to the SMB service (TCP port 445).

#### Documentation and Communication

- Recorded the initial investigation as an internal note.
- Documented the technical resolution in a second internal note.
- Prepared a response informing the requester that the issue had been resolved.
- Updated the ticket status to **Resolved**.

### Incident 2: Disabled Active Directory Account

- **Requester:** Sarah Johnson
- **Help Topic:** Technical Issue / Account & Access
- **Priority:** High
- **SLA Plan:** Default SLA
- **Assigned Agent:** IT Administrator
- **Department:** IT Support

#### Investigation

The user was unable to sign in to the corporate Windows workstation.

Windows displayed the following authentication error:

"Your account has been disabled. Contact your administrator."

The Active Directory account (`sarah.johnson`) was found disabled in the domain.

#### Resolution

The account was re-enabled using Active Directory Users and Computers on `WS2022-DC01`.

Validation included:

- Confirmation that the account was enabled.
- Successful authentication to the Windows 11 workstation using the existing domain credentials.
- No password reset required.

#### Documentation and Communication

- Recorded the investigation and account status as an internal note.
- Documented the account reactivation and successful login validation.
- Informed the requester that access had been restored.
- Updated the ticket status to **Resolved**.

## Validation

The ticket histories were reviewed to verify:

- Correct help topic and department selection.
- Priority and SLA configuration.
- Assignment to the IT Administrator agent.
- Internal investigation and resolution notes.
- Requester communication.
- Ticket status updates after resolution.

## Results

Successfully completed two simulated Help Desk incident lifecycles using osTicket.

The exercises demonstrated practical understanding of:

- Ticket creation and classification.
- Incident prioritization and SLA management.
- Ticket assignment and ownership.
- DNS and Active Directory troubleshooting.
- Technical documentation using internal notes.
- Requester communication.
- Ticket status management and resolution.

**Note:** These were simulated support scenarios based on a personal Windows Server and Active Directory lab. External email delivery was not validated.
