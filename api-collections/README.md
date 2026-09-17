# Interview Platform: Bruno collection

Requests for testing core-api by hand, grouped by role.

## Prerequisites

- The [Bruno](https://www.usebruno.com) desktop app.
- core-api running locally. See the `platform` repo's README for that; the
  default `baseUrl` below assumes `docker compose up` from there, exposing
  core-api on `http://localhost:4000`.

## Opening this collection

In Bruno: **Open Collection**, then select this folder. Pick the **Local**
environment from the environment selector in the top right before running
anything, it holds `baseUrl` and every variable the requests below read
from and write to.

## Folders

### Super Admin

Run in order, top to bottom:

1. **Bootstrap Admin**, creates the platform's one super admin. Works once,
   against a fresh database.
2. **Login**, use this instead once a super admin already exists.
3. **Get Me**
4. **Invite Hiring Manager (New Company)**
5. **List Invitations**, picks the invite from step 4 out of the list and
   saves its token and id, standing in for the email a real invitee gets.
6. **Resend Invitation** and 7. **Cancel Invitation** are both optional and
   both alter the invite from step 4, run them last if at all. Cancelling
   removes the invite the Hiring Manager folder depends on.
8. **Logout**

### Hiring Manager

Run after the Super Admin folder has gone at least through step 5:

1. **Resolve Invite**, the public page an invite link resolves to.
2. **Accept Invite**, sets the password and creates the hiring manager's
   account and company together.
3. **Login**, use this instead once the account already exists.
4. **Get Me**
5. **Invite Peer Hiring Manager**, into the same company, no new company
   created.
6. **List Invitations**, scoped to this hiring manager's own company.
7. **Logout**

## Candidate

Not included. Candidates aren't login users in core-api yet, there's no
account, token, or endpoint for them to call. Add a Candidate folder here
once that exists.

## Variables

Everything a request needs or produces lives in `environments/Local.yml`.
Values ending up blank at first (`superAdminToken`, `hmInviteToken`,
`hmInvitationId`, `hmToken`) get filled in automatically as you run the
requests above, in order. `superAdminEmail` and `superAdminPassword` must
match the `SUPER_ADMIN_EMAIL` and `SUPER_ADMIN_PASSWORD` core-api was
started with, see the `secrets-vault` repo.
