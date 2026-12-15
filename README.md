# Security write-ups

Short write-ups of web security labs I have worked through. Each one covers what the issue was, how I confirmed it, the root cause, what it would let an attacker do, and how to fix it.

Everything here is from training labs (PortSwigger Web Security Academy). Nothing here is a finding from a live site. Anything I find on a real target gets published only after the program that owns it allows it.

## Write-ups

| # | Title | Issue | Severity |
|---|---|---|---|
| 1 | [Chained clickjacking and DOM-based XSS in a user feedback form](clickjacking-dom-xss.md) | Clickjacking plus DOM-based XSS | Medium |

![Clickjacking labs solved, including both Practitioner labs](images/clickjacking-labs-solved.png)

All five Clickjacking labs marked Solved, including the two Practitioner ones: Exploiting clickjacking vulnerability to trigger DOM-based XSS, and Multistep clickjacking.

## How each one is laid out

- Summary
- What I did, in the order I did it
- Root cause
- Impact
- Remediation
- Severity, with the reasoning
- Evidence

## About me

Computer science student in Egypt, working toward web application penetration testing. I keep these write-ups in one place so I can show the work instead of describing it.
