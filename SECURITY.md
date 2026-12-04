# Security policy

Guided Intake handles requester conversations and can be configured to store full transcripts, so security reports are taken seriously.

## Reporting a vulnerability

Please **don't open a public issue** for a security problem. Use GitHub's private reporting instead: **Security → Report a vulnerability** on this repository.

Include:

- What you found and how to reproduce it (API calls, roles involved, ServiceNow release)
- What an attacker could read, change or bypass
- Any suggested fix

You'll get an acknowledgment within 5 business days.

## In scope

- ACL or role bypasses, such as reading another requester's session or writing a protected field
- Retention bypasses, such as storing a summary or transcript the profile's retention setting excludes
- Submit-path issues, such as creating a target record the requester couldn't create directly

## Out of scope

- Issues in ServiceNow itself, in Claude, in Microsoft Copilot or in an agent front end you built. Report those to the vendor.
- Misconfiguration on your own instance, such as granting `x_312586_gintake.admin` broadly
