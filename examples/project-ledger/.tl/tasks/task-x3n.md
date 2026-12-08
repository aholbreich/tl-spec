---
id: task-x3n
title: Add login validation
status: pending_human
priority: medium
type: task
created_at: 2026-05-17T00:35:00Z
updated_at: 2026-05-17T01:15:22Z
created_by: human
assignee: null
depends_on:
  - task-k5g
claim:
  actor: null
  claimed_at: null
  expires_at: null
  heartbeat_at: null
pending:
  question: |-
    Which message should we show for an invalid email?
    The current draft says “Enter a valid email address.”
  requester: pi
  requested_at: 2026-05-17T01:15:22Z
tags:
  - auth
references:
  - login-rules.md
  - src/auth/login.go
  - tests/auth/login_test.go
  - https://example.org/issues/412
---

## Description

Apply the agreed validation rules to the login form.

## Test cases

| Input | Expected result |
|---|---|
| Empty password | Reject before submitting the form. |
| Email without a domain | Reject and show the email validation message. |

## Notes

- 2026-05-17T01:02:11Z [pi] note: Empty passwords and malformed email addresses are rejected in unit tests.
- 2026-05-17T01:03:00Z [pi] blocked: The shared login test service is offline; the form submission check cannot run.
- 2026-05-17T01:07:00Z [human] note: The test service is back online. Retry the submission check.
- 2026-05-17T01:11:00Z [human] resolved: Keep the submit button enabled and show validation errors when the user submits.
- 2026-05-17T01:14:00Z [pi] note: Verified that an invalid address shows an inline error and sends no request. Only the message wording is undecided.
