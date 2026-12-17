# Access and authentication

These are requirements and questions. API support and authentication methods are unverified.

## Public access

A–F are public. Confirm which records and fields may be returned.

## User authentication

G–L require authentication. Confirm supported sign-in and sign-out flows.

## Team leader permissions

TBD which teams, lineups and actions are allowed.

## Volunteer permissions

TBD which assignments and actions are allowed.

## Organizer permissions

TBD who can review, edit and finalize results.

## Record-level authorization

Require backend enforcement for each protected record. Scope rules TBD.

## Field-level authorization

Require backend enforcement of readable and writable fields. Field lists TBD.

## Session and token management

TBD whether sessions or tokens apply and how expiration and revocation work.

## Credential protection

Keep passwords, private keys and administrator credentials out of static files, logs and Git.

## CORS configuration

Confirm permitted development and hosting origins. Require backend authorization independently of CORS.

## Source review

[Portal.png](design-sketches/Portal.png) confirms public A–F and authenticated G–L only. [2026北卡华人匹克球友谊赛-比赛规则.pdf](reference/2026%E5%8C%97%E5%8D%A1%E5%8D%8E%E4%BA%BA%E5%8C%B9%E5%85%8B%E7%90%83%E5%8F%8B%E8%B0%8A%E8%B5%9B-%E6%AF%94%E8%B5%9B%E8%A7%84%E5%88%99.pdf) §§VIII, XI–XII define tournament responsibilities. They confer no documented API privileges.

[2026北卡华人匹克球友谊赛-Table Schema.xlsx](reference/2026%E5%8C%97%E5%8D%A1%E5%8D%8E%E4%BA%BA%E5%8C%B9%E5%85%8B%E7%90%83%E5%8F%8B%E8%B0%8A%E8%B5%9B-Table%20Schema.xlsx) includes Teams.Password (3), HT Password and GT Password (69–70, 100–101), V Password (102). Their presence establishes no login protocol. Exclude them from public responses and never compare credentials in browser code. Restrict contact fields (31–32, 50–51, 61–62), submitters and signatures (87–88, 95–96), volunteer and committee information (103–106) and internal notes pending explicit policy. Confirm roster consent and access to check-in data.

Obtain role × record × field permissions for read, submission, confirmation, correction and finalization. Verify opponent lineup confidentiality before simultaneous submission, post-submission locks, assigned volunteer scope and committee-only rulings. These are proposed controls. Identity binding, backend enforcement and audit trail are TBD.
