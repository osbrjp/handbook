---
title: "1Password Usage Policy"
section: "Policies"
parent: "security-policy"
nav_label: "1Password"
sort: 850
visibility: internal
---

# 1Password Usage Policy

This policy builds on the [Security Policy](/security-policy), [Access Control](/access-control), [Application Security](/application-security) §3-12, the [CI/CD Pipeline](/ci-cd-pipeline) §3-4 and §3-7, [Supply Chain & Risk](/supply-chain-risk) §3-4 and §4, and [Incident Management](/incident-management), plus what we learned in the trial.

## 1. Purpose and scope

1Password is OSBR's password manager for work credentials. This policy covers every employee and every external collaborator who is given access to it.

1Password is for **people and local development**. It is not where production systems get their secrets. The one narrow exception, for CI jobs that have no OIDC path, is in §6.

We use the **1Password Teams Starter Pack**: a flat price for up to 10 people, with extra seats available up to 20, and up to 5 guests. It includes shared vaults, share links, the developer tools (`op` CLI, `op run`, Environments) and service accounts. Upgrading to Business is reconsidered only if we need SSO from Google Workspace, custom groups, or more guests (see §11).

## 2. What goes in 1Password

**Belongs in 1Password:**
- Logins for work services: GitHub, Slack, Google Workspace, cloud consoles, client admin panels, third-party tools.
- Shared team logins we cannot avoid, such as a client's CMS admin.
- Local development secrets: API keys for development and test, `.env` values, sandbox credentials.
- One-time-code (TOTP) seeds and recovery codes for ordinary work accounts. Admin accounts are different (see §7).

**Does not belong in 1Password:**
- Production runtime secrets. These stay in the platform's secret store, such as AWS Secrets Manager or SSM Parameter Store, under Application Security §3-12.
- CI/CD credentials. CI uses OIDC, under CI/CD Pipeline §3-4. The only exception is the service-account token described in §6, and that token lives in the CI platform's secret store, not as a 1Password item anyone can read.
- Break-glass credentials. These are kept on paper, sealed and locked away (§8), under Access Control §5-4.
- Second factors for admin accounts (§7).
- Personal, non-work passwords in shared vaults.

## 3. Vaults, roles and access

- **Exactly two Owners, who are also the administrators.** Two people hold both the Owner and Administrator roles, so the account never depends on one person, and either one can recover the other's account. Who they are is recorded internally, not in this handbook. Nobody else is given these roles without the change being agreed and recorded.
- **One shared vault per project or client.** Access follows least privilege (Access Control §5-3): only the people working on it.
- **Company credentials go in shared vaults, never in a Private vault.** That way they can be handed over, and removed when someone leaves.
- **Vault names should not reveal client names** when the vault list is likely to be screen-shared or screenshotted (Security Policy, devices §5 and §10). Use the project's internal code name.
- **External collaborators join as guests.** A guest sees only the one vault they need. The Starter Pack allows up to 5 guests.
- **Service-account vaults are separate** (§6). A vault that a service account can read holds only that job's secrets, and people do not use it day to day.

## 4. Sharing credentials

- Share a credential by putting it in the right shared vault, or with 1Password's share link, limited to the recipient's email and set to expire (one day or less, or one view, where possible).
- **Never paste a secret into Slack, email, GitHub, Google Docs or a ticket.** That includes DMs. A message can point to the 1Password item; it never holds the value. This replaces Security Policy, accounts §4.
- Secrets already sitting in chat must be moved into 1Password and **rotated**, because the old message is still readable.

## 5. Local development

- Keep secret values out of the repository (Security Policy, accounts §3). Use `op run` with a template file of `op://` references, or a 1Password Environment, instead of a plain `.env` that has to be passed around.
- A template of `op://` references may be committed to a **private** repository. It shows where a secret lives, not its value. Don't commit one to a public repository.
- A plain `.env.local` is still allowed for one person's own overrides. It must stay gitignored and must not be shared.
- **AI agents** may run commands through `op run` so that values are injected at run time. They must not print, log or paste secret values into chats, issues or PRs.

## 6. CI/CD and production

**The rule.** Production and CI do not read from 1Password. CI uses OIDC; servers use IAM roles; runtime secrets live in the platform secret store (CI/CD Pipeline §3-4, Security Policy accounts §2). Using 1Password does not change the ban on long-lived, high-privilege keys such as AWS access keys and GitHub PATs.

**The exception: a 1Password service account, only where there is no OIDC path.** Some targets, such as the website CMS, cannot accept an OIDC identity, so CI has to hold *some* credential. In that case, a 1Password service account is allowed, because it is narrower, expires, and is easier to rotate and audit than pasting the target's own key into CI. A service-account token is still a long-lived secret, so every use is a recorded exception with all of these controls:

1. **Record it first.** Add an entry to the project's risk register (Supply Chain & Risk §4-2): what the job needs, why there is no OIDC path, who signed off, and a re-evaluation date no more than 6 months away. If the target later supports OIDC, move to OIDC and delete the service account.
2. **One service account per job.** Name it after the job and repository it serves, such as `ci-website-cms`. Never share one across projects.
3. **One dedicated vault, read-only.** The service account gets `read_items` on a single vault holding only the secrets that job needs. No write or share permission, and never access to a team's everyday vault.
4. **The token expires.** Create it with an expiry (`--expires-in`) of 90 days or less, and rotate it before then. Also rotate it immediately when anyone who could see the CI secrets leaves the project.
5. **The token lives only in the CI secret store.** Scope it to the one repository and to a protected deployment environment, so that only protected branches can use it. It must never be available to pull requests from forks.
6. **Pin the tooling.** Load secrets with the `op` CLI or 1Password's official GitHub Action, pinned to an exact version or commit SHA (Supply Chain & Risk §3-4).
7. **Never expose values.** Keep log masking on. Never `echo` a secret, write it to an artifact, or pass it to a step that doesn't need it.
8. **Leaks are incidents.** If the token is exposed, revoke it in 1Password at once, then follow §10.

The Teams plan limits a service-account token to 1,000 reads an hour and the account to 5,000 requests a day. A CMS deploy needs only a handful. If a job needs more than that, it should not be using 1Password.

**Production servers never read from 1Password**, even under this exception. The exception covers CI jobs only.

## 7. Securing the 1Password account and second factors

**Every 1Password account:**
- Two-factor authentication on the 1Password account itself (Security Policy, accounts §1). A passkey or security key is preferred over a one-time code.
- Keep your Emergency Kit offline and private, for example printed at home. Never store it in Google Drive, chat or a photo library.
- Lock 1Password when the device sleeps. Devices already have to lock after 5 minutes (Security Policy, devices §2).
- Don't open 1Password while screen sharing.

**Second factors for ordinary work accounts.** Passkeys or MFA are mandatory on every work account (Security Policy, accounts §1). Prefer a passkey wherever the service supports one. Where it only supports one-time codes, storing the TOTP seed in 1Password, next to the login, is allowed. This still protects against the most common attack, a leaked or reused password, and it keeps codes from being lost on a single phone.

**Second factors for admin and high-privilege accounts.** These include cloud root or organisation admin, Google Workspace super admin, the domain registrar, GitHub organisation owners, and the 1Password owner accounts themselves. Here the second factor must be **phishing-resistant and kept outside 1Password** (Access Control §5-2): a hardware security key, or a passkey bound to the person's own device, not synced into a 1Password vault. One stolen vault must never be enough to take over an admin account. Each admin registers **two** security keys, and the backup key goes in the break-glass envelope (§8).

## 8. Break-glass (emergency access)

Access Control §5-4 requires a written break-glass path for when normal admin access is unavailable: a lost device, a locked-out admin, or a 1Password outage.

**What is kept.** For each top-level admin account (cloud root, Google Workspace super admin, domain registrar, GitHub organisation): the account's recovery codes, the backup security key where there is one, and any password that is needed and not recoverable another way. The 1Password account itself does not need a break-glass copy: the two Owners can recover each other's accounts.

**Where it is kept.** On paper and physical keys only, never digital. Each set goes in a **numbered, tamper-evident envelope**, kept in a **locked, access-controlled location**. Only the two Owners can open it.

**The register.** A list of envelopes, with their seal numbers, what account each covers (no secret values), and the date sealed, is kept as a note in the admin vault in 1Password.

**Using it.**
1. Open an envelope only when normal admin access has failed and the work can't wait.
2. Tell the other admin before opening it, or immediately after if they can't be reached.
3. Record the use as an incident under [Incident Management](/incident-management): who, when, which envelope, and why.

**Afterwards.** Rotate every credential the envelope held (new recovery codes, new password, re-register the backup key), seal a new envelope, and update the register, within 2 working days.

**Checks.** Every quarter, with the access review (§9), check that every envelope is present, sealed, and matches its seal number in the register. A broken or missing seal is treated as a use: rotate the contents and report it. At least once a year, rotate the contents even if nothing happened, so that stale recovery codes are never discovered during an emergency.

## 9. Joining, leaving and reviews

- **Joining:** an admin invites the person and adds them only to the vaults they need. This becomes part of on-boarding §1-2.
- **Leaving a project or the company:** remove access the same day, and rotate every shared credential they could see, including service-account tokens for that project (§6). This follows Security Policy, devices §6.
- **Quarterly:** review vault membership, guests, service accounts and their expiry dates, and the break-glass envelopes (§8), along with the other access reviews (Security Policy, accounts §7).

## 10. If a secret leaks

If a secret was pasted in chat, committed, shown on a screen share or caught in a screenshot:
1. Revoke or rotate it immediately.
2. Update the 1Password item.
3. Report it under [Incident Management](/incident-management).

## 11. Why 1Password

While we were trialling 1Password in December 2026, a team member asked a fair question: why not Bitwarden? It is open source, generally cheaper, and can be self-hosted, and it would have done the basic job of shared vaults well.

We stayed with 1Password for three reasons:
- **The trial had already proved the developer workflow.** `op run` with `op://` templates, and Environments for development secrets, worked on real projects with no `.env` file on disk. Switching would have meant proving all of that again.
- **We don't want to run it ourselves.** Self-hosting is Bitwarden's main advantage, but a password manager is the most sensitive server we could operate. Our policies prefer buying security-critical services over building and running them (Access Control §3-1).
- **The price fits a team our size.** The Teams Starter Pack is a flat price for up to 10 people, so cost was not a reason to switch.

This is not a permanent verdict. Re-evaluate both tools if we outgrow the Starter Pack (more than 20 people, or a need for SSO or more guests), or if the price changes significantly, and record the comparison in the risk register (Supply Chain & Risk §4-6).
