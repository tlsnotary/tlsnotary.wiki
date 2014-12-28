After the auditee lets the auditor know which URL is to be audited,
the auditor negotiates with the server a TLS ticket and passes the
ticket to the auditee together with all TLS keys (sans the sever mac key).

This way the auditee can perform the audit at any time at his convenience
without having the auditor be online.
The auditor has to "refresh" the TLS tickets, so that it doesnt expire 
before the auditee performs the audit.
Refreshing means re-establishing a TLS connection with this ticket.
The ticket expiration time is usually 6-24 hours. 