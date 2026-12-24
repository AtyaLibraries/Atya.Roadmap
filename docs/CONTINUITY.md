# Maintainer continuity and account-recovery plan

Status: Draft for owner and Coordinator review (ATYA-089). Not yet rehearsed.
Inventory date: 2026-12-09. The inventory was read from live state with read-only calls; every gap is listed in [Gaps in the inventory](#gaps-in-the-inventory).

This document is public. It contains no secret values, no recovery codes, no e-mail addresses and no account identifiers beyond public GitHub logins. Where a fact lives only in a private place, the document names the place and leaves the content out.

## Why this exists

AtyaLibraries is operated by one person. The ecosystem is marketed to adopters who ship it in production. Today a single lost account, a single lost second factor or a single billing failure can stop releases for good, and nothing tells adopters what to expect if maintenance stops (DEC-017, ATYA-089).

Rule that shapes everything below: **a second account owned by the same person is a recovery path, not independent ownership.** It protects against lost access. It does not protect against compromise, coercion, incapacity or disappearance of that person. This document never describes it as a second maintainer, and it does not enable controls that only make sense with two people (see [Accepted-risk register](#accepted-risk-register)).

## Inventory

### GitHub organization `AtyaLibraries`

| Item | Live state | Note |
|---|---|---|
| Owners | 1 (`aasulyan`) | single point of failure |
| Members | 1 (the same person), 0 outside collaborators, 0 pending invitations | |
| Teams | 0 | `Atya/.github/CODEOWNERS` names `@AtyaLibraries/maintainers`, which does not exist, so code-owner review cannot take effect (finding F-3) |
| Plan | Free, 1 seat | private repositories cannot use rulesets or branch protection (finding F-5) |
| Organization 2FA requirement | **not enabled** | finding F-1; the owner's own 2FA is not observable from outside |
| Verified organization | no | no custom domain depends on it |
| Default repository permission | read | |
| Members can create repositories | yes | irrelevant while there is one member |
| Repositories | 39: 10 active (8 public, 2 private: `platform`, `Atya.Admin`) and 29 archived (the pre-monorepo package repositories and `github-workflows`) | |

### Branch and tag protection

| Repository | Branch rules on `main` | Rulesets |
|---|---|---|
| `Atya` | none (not protected) | none |
| `publisher` | none | none |
| `Atya.Roadmap` | none | none |
| `platform` (private) | not readable on the Free plan | not readable |
| organization-level rulesets | not readable (needs `admin:org`) | not readable |

Release tags (`<PackageId>/v<SemVer>`) have no tag-protection rule. The "never move or delete a release tag" rule is a convention only (finding F-4).

### Secrets, variables and environments (names only, never values)

| Where | Kind | Name | Notes |
|---|---|---|---|
| `platform` | repository secret | `FLEET_AUDIT_TOKEN` | used by the drift audit; type, scope, owner and expiry are not observable; if it is a personal access token it dies with the account (finding F-6) |
| `Atya.Templates.NuGetPackage` | repository variable | `REQUIRE_SIGNED_PACKAGES` | not a secret |
| `publisher` | environment | `production` | deployment branches: `main`; **no required reviewers, by owner decision of 2026-12-24** (publisher#18 closed as not planned; accepted risk AR-2); administrators can bypass |
| `Atya.Templates.NuGetPackage` | environment | `production` | deployment branches: `development` and `v*` (stale after ADR-13, finding F-7); required reviewer: the owner, self-review allowed |
| `AtyaLibraries.github.io` | environment | `github-pages` | deployment branch `main` |
| `Atya`, `publisher`, `Atya.Roadmap`, `Atya.Admin`, `Atya.Templates.UiAutomation`, `renovate-config`, `.github`, `AtyaLibraries.github.io` | repository secrets and variables | none | |
| organization | secrets, variables, Dependabot secrets | not readable | needs `admin:org` (gap G-1) |

There is no NuGet API key stored anywhere that is visible. The release trigger no longer needs a dispatch token (ATYA-151); if an organization secret or token from the earlier design still exists, it is in the unreadable organization scope.

### Release path and trusted publishing (OIDC)

- A release is `gh workflow run publish.yml` in `AtyaLibraries/publisher`. The `publish` job runs in environment `production` with `id-token: write`, verifies the attested bytes, then exchanges the GitHub OIDC token for a short-lived NuGet API key through `NuGet/login` (pinned by commit) and pushes. No long-lived NuGet key is configured.
- The `user` input of that step is the nuget.org profile whose trusted-publishing policy authorizes the run. That profile must stay a package owner or every release fails.
- The trusted-publishing **policies themselves live in the nuget.org account**, not in GitHub. They cannot be read through any API available to this inventory (gap G-2). The values to recreate them are below and are not secret.

### nuget.org

| Item | Live state |
|---|---|
| Packages owned by the profile | 32 (31 live packages plus `Atya.Foundation.Time`, retired in the monorepo move) |
| Owners per package | exactly one, the same profile, on all 32 (read from the public nuget.org search index) |
| Second owner | none |
| nuget.org organization | none known |
| Account 2FA and recovery | not observable. nuget.org signs in through a Microsoft account (or Entra ID), so recovery of that Microsoft account is the real recovery path (gap G-3) |

### Domains, Pages and DNS

- One GitHub Pages site: `atyalibraries.github.io`, built by workflow from `main`, HTTPS enforced.
- No custom domain, no `CNAME`, no verified organization domain. There is no DNS registrar or certificate to lose.
- Atya.Roadmap and Atya do not publish Pages.

### Billing

- GitHub: Free plan, 1 seat, a billing e-mail is set (value deliberately not recorded here). Payment-method and spending-limit state are not readable (gap G-4).
- nuget.org: free; no billing.
- Billing matters because Actions, and therefore every release, depend on the account being in good standing. A billing failure on a one-person organization has no second person to notice.

### Integrations

GitHub App installations, organization webhooks and deploy keys are not readable with the available scopes (gap G-1).

## Single points of failure

| # | Failure | Effect | Today's mitigation |
|---|---|---|---|
| S1 | GitHub owner account locked or lost | no one can administer the organization; Actions settings, environments and ownership frozen | none documented |
| S2 | nuget.org profile or its Microsoft account lost | no new versions can ever be pushed to any of the 32 packages; ownership transfer needs NuGet support | none documented |
| S3 | Trusted-publishing policy deleted or the profile loses ownership | releases fail with an authorization error | the values are recorded below |
| S4 | `FLEET_AUDIT_TOKEN` expires or its owner account is lost | drift audit silently degrades to the default token | the workflow reports the fallback |
| S5 | Billing failure | Actions stop; branch rules and environments can be disabled by the platform | none |
| S6 | Owner incapacitated or unavailable | all of the above, plus no one can tell adopters what is happening | none |

## Recommendations

Each recommendation states why. "Owner" means it needs the owner's own accounts; no recommendation here asks anyone to share a secret.

**R1. Require 2FA for the organization.** Setting the organization 2FA requirement to on (F-1) costs nothing with a sole owner who already uses 2FA and removes the chance that a future member joins without it. Before turning it on, confirm that the owner's account has 2FA and at least two second factors, because enabling it would otherwise lock the owner out.

**R2. Keep two independent second factors and two copies of the recovery codes for every account that gates releases (GitHub, the nuget.org Microsoft account).** Use at least two hardware security keys or passkeys on different devices, plus the recovery codes stored offline in two physically separate places. The reason is that a lost phone must never be the only way in. Where the codes are kept is an owner decision (question 2 below); the repository never stores them.

**R3. Write down, and rehearse once, the organization break-glass procedure** ([Break-glass procedure](#break-glass-procedure)). A recovery path that has never been run is a hope, not a plan. The rehearsal is a tabletop that touches no secret: it checks that each step's prerequisite is reachable.

**R4. Decide nuget.org ownership deliberately** (owner question 4). Options, with reasoning:
1. *Stay single-owner.* Lowest exposure to a second person's mistakes; leaves S2 fully open. Acceptable only with R2 in place.
2. *Add a second personal owner who is a distinct trusted person.* This is the only option that is independent ownership. It requires someone willing to hold publishing rights; they can push any version of any package, so choose by trust, not convenience.
3. *Add a second account of the same person.* Cheap recovery path for a locked-out profile; independent of nothing else. Record it as a recovery path, never as a second maintainer.
4. *Move the packages under a nuget.org organization.* Ownership then does not depend on one personal profile, and administrators can be added or replaced. Verify that the trusted-publishing policy can be owned by the organization before relying on it. Recommended to evaluate regardless of the choice above.

**R5. Keep the trusted-publishing recreation values in this document and re-check them after every change to the publisher** ([Trusted-publishing recovery](#trusted-publishing-recovery)). The policy is the only credential-like asset that exists only in a third-party account; knowing its inputs makes it recreatable in minutes.

**R6. Replace `FLEET_AUDIT_TOKEN` with a GitHub App installation token** (or, at minimum, a fine-grained personal token with an expiry date recorded in the secrets inventory). Reason: a personal token disappears with its owner (S4) and gives no audit trail of who acts.

**R7. Keep the secrets inventory outside the repository and keep this document's name-only table in step with it** (owner question 3). The inventory must say, for each secret: purpose, owner, scope, creation and expiry date, and how to rotate it. Reason: rotation after a suspected compromise is only fast if the list is complete.

**R8. Restore branch and tag protection on the public repositories** (F-4, F-5). The public repositories can use rulesets on the Free plan. Minimum: require pull requests and the CI checks on `main`, block force-push and deletion, and protect tags matching `*/v*` and `v*` from update and deletion. Reason: the immutable-release rule currently rests on convention. Note that with a sole owner these rules constrain mistakes and compromised automation, not the owner; do not describe them as two-person review. The private `platform` repository cannot have them on Free; making it public or moving to a paid plan is a separate decision.

**R9. Fix `CODEOWNERS`** (F-3): point it at an existing user or create the team. Until then it implies a review that cannot happen.

**R10. Keep required reviewers off on `publisher`'s `production` environment, as the owner decided on 2026-12-24 (publisher#18 closed as not planned), and clean up the stale deployment-branch policy on the templates' `production` environment (F-7).** Reason for the first part: in an organization with one member the reviewer would be the person who started the run, so an approval would be a pause, not a control, and the owner chose not to add it. What still stands between a dispatch and a published package is listed in AR-2; describe the release path in those terms and never as "approved by a reviewer". The second part is separate and unchanged: the templates' `production` environment still allows the branches `development` and `v*` (F-7), which no longer match ADR-13, and it keeps its own required reviewer (the owner, self-review allowed); the owner's decision covered the publisher environment only.

**R11. Make billing observable.** Use a monitored billing mailbox, set a spending limit, and put the billing review on the same calendar reminder as secret rotation. Reason: S5 has no second person to notice.

**R12. Publish the archival and end-of-life policy below, and link it from the `.github` profile README and every package README at the next release of each.** Adopters need to know what happens if maintenance stops before it happens.

## Break-glass procedure

Preconditions that must be true before it is ever needed: R2 is done and the location of the recovery material is known to the owner (owner question 2).

**A. Lost GitHub access, owner still reachable**
1. Use a registered second factor; if none works, use a recovery code.
2. If both fail, start GitHub account recovery with the verified e-mail on the account and, if configured, an SSH key or a previously used device. Expect a manual review of several days.
3. While access is lost, no release can run: the publish workflow needs the `production` environment, which needs an administrator to approve or change.
4. After recovery: rotate every token and key the account owned (the `FLEET_AUDIT_TOKEN` source first), review the audit log and the list of authorized applications and sessions, and re-register second factors.

**B. Lost nuget.org access**
1. Recover the Microsoft account that backs the profile; sign in; confirm that all 32 packages still list the profile as owner.
2. If the profile is gone, contact NuGet support through the package page's "Contact owners / Report" path and the support form to request ownership transfer, stating the repository evidence (public source, tags, publisher run history, attestations). Without a second owner this is the only path and it is slow.
3. After recovery, recreate or re-verify the trusted-publishing policy.

**C. Organization ownership recovery**
1. A sole owner who recovers personal access recovers the organization.
2. If the personal account is permanently lost, GitHub Support can be asked to recover organization ownership; evidence: public repository history, payment records on the billing e-mail, control of the DNS or e-mail in the billing contact. This path exists but is not instant or guaranteed. It is the reason R4 option 2 and a distinct second owner are the real fix.

**D. Suspected compromise of the release pipeline**
1. Delete the trusted-publishing policy in nuget.org first (this stops all pushes regardless of GitHub state).
2. Disable the `publish.yml` workflow in `publisher`, rotate tokens, review the run history and attestations for unexpected versions.
3. Published versions are immutable: do not delete or retag. Publish a fixed higher version and deprecate the affected one with a reason.
4. Recreate the policy only after the cause is understood.

**Rehearsal.** The first rehearsal is a tabletop run by the owner that confirms, without reading any secret: (1) a second factor other than the primary device can sign in to GitHub; (2) the recovery-code location can be opened and shows codes exist (do not copy them); (3) the same two checks for the nuget.org Microsoft account; (4) the trusted-publishing policy page can be opened and matches the table below; (5) the list of owners on three sampled packages matches the plan. Record the date and the outcome of each check in the table below. This section stays marked "not rehearsed" until the table is filled in.

| Check | Date | Result | Evidence reference (no secrets) |
|---|---|---|---|
| GitHub second factor sign-in | | not yet run | |
| GitHub recovery codes reachable | | not yet run | |
| nuget.org second factor and recovery path | | not yet run | |
| Trusted-publishing policy matches table | | not yet run | |
| Owners on sampled packages | | not yet run | |

## Trusted-publishing recovery

Recreate the policy in nuget.org (account menu, trusted publishing) with:

| Field | Value |
|---|---|
| Repository owner | `AtyaLibraries` |
| Repository | `publisher` |
| Workflow file | `publish.yml` |
| Environment | `production` |
| Policy owner | the nuget.org profile that owns the packages (the `user` input in the `NuGet/login` step of `publish.yml`) |

Facts to keep true: the publishing job runs in environment `production` and has `id-token: write`; the allowlist in `publisher` decides which package ids and repositories may publish. If the workflow file is renamed or the environment renamed, update the policy in the same change or releases fail closed.

## Archival and end-of-life policy for adopters

States, in order:

| State | Meaning | What adopters can rely on |
|---|---|---|
| Active | maintained, releases on a normal cadence | security and bug fixes, responses to issues |
| Maintenance | security fixes only | published versions keep working; no new features |
| Frozen | no releases | published versions stay on nuget.org, installable and immutable |
| Archived | repositories read-only | source remains public under MIT; anyone may fork |

Rules:
- **Trigger.** If there is no release, issue response or commit for 180 days, the repository README gains a notice "no longer actively maintained" and the package moves to Maintenance. After a further 180 days with no security response it moves to Frozen, and the repositories are archived by whoever holds administrator access (successor or GitHub Support on request).
- **What is never done.** Published packages are not unlisted or deleted except for a security or legal reason, and tags are never moved or deleted. Deprecation on nuget.org carries a reason and, where one exists, an alternative package.
- **Retired packages.** `Atya.Foundation.Time` (retired in favour of the BCL `TimeProvider`, ADR-02) is the precedent: archived repository, and a deprecation message pointing to the replacement is the intended treatment (its nuget.org deprecation state was not checked).
- **Forks.** The MIT license permits adopters to fork. A successor or fork must publish under its own package ids; existing ids remain owned by the current nuget.org owners.
- **Announcement.** A state change is announced in the repository README, the organization profile README and the package description of the next version, if there is one.

## Accepted-risk register

| Id | Risk | Why it is accepted today | Trigger that ends the acceptance |
|---|---|---|---|
| AR-1 | There is no human two-party control over releases, organization settings or nuget.org. | The ecosystem has one maintainer. A second account of the same person is not a second party and is not used to claim otherwise. | A distinct second maintainer exists. Then, in this order: add them as a second organization owner; add them as a nuget.org owner (R4 option 2 or 4); enable required reviewers with `prevent_self_review` on the `production` environments, each person reviewing the other's releases (this also ends AR-2); require one approving review from the other maintainer on `main` and on `CODEOWNERS` paths; record the date here. |
| AR-2 | Required reviewers on `publisher`'s `production` environment are off. | **Accepted by owner decision, 2026-12-24** (publisher#18 closed as not planned; it was off since 2026-11-27 and was first meant to be temporary). With one organization member a reviewer would approve their own run. Controls that remain, checked on live state on 2026-12-24: the environment deploys from `main` only (one deployment branch policy; administrators can bypass); the publisher allowlist decides which package ids and repositories may publish; the run requires the release tag to exist and its commit to equal the commit it checked out, and the tag prefix must equal the package id inside the `.nupkg`; the built bytes are attested and verified again before any credential is requested, and the NuGet key is a short-lived OIDC key; the organization has one member. | A second maintainer exists, or the owner changes the decision. |
| AR-3 | The private `platform` repository has no branch protection (Free plan). | Single committer; the repository is not on the release path. | A paid plan or the repository becoming public. |
| AR-4 | nuget.org has a single owner profile. | Owner decision pending (question 4). | The owner answers question 4. |

## Owner answers

> **These four questions are intentionally unanswered. They need the owner's decision; nothing in this document is valid for them until they are filled in.**

1. **Backup owner for the organization and the packages.** Who, if anyone, is the distinct person who would hold GitHub organization ownership and nuget.org ownership if the owner cannot act? Answer: _unanswered_.
2. **Where the 2FA recovery codes are kept.** Name the locations (not the codes) for the GitHub account and the nuget.org Microsoft account, and who besides the owner can reach them. Answer: _unanswered_.
3. **Where the secrets inventory lives.** Name the place (not its contents), who can read it, and the rotation reminder that points to it. Answer: _unanswered_.
4. **Whether nuget.org gets a second owner.** Choose among R4 options 1 to 4, or another. Answer: _unanswered_.

## Gaps in the inventory

| Id | What could not be inventoried | Needed to close it |
|---|---|---|
| G-1 | Organization-level secrets, variables, Dependabot secrets, rulesets, GitHub App installations, webhooks, deploy keys | a run with the `admin:org` scope, by the owner |
| G-2 | The nuget.org trusted-publishing policies and their owner | the owner signing in to nuget.org and comparing with the table above |
| G-3 | The 2FA methods and recovery configuration of the GitHub owner account and of the nuget.org Microsoft account | the owner (these are not exposed by any API, by design) |
| G-4 | GitHub payment method, spending limit, billing history | the owner, in billing settings |
| G-5 | Branch protection and rulesets of the private `platform` repository | not readable on the Free plan |
| G-6 | The type, scope and expiry of `FLEET_AUDIT_TOKEN` | the owner |

## Findings summary

| Id | Finding | Recommendation |
|---|---|---|
| F-1 | Organization 2FA requirement is not enabled | R1 |
| F-2 | Single owner on GitHub and on nuget.org for all 32 packages | R2, R4, AR-1 |
| F-3 | `CODEOWNERS` names a team that does not exist | R9 |
| F-4 | No tag protection for release tags; no ruleset on `Atya`, `publisher`, `Atya.Roadmap` | R8 |
| F-5 | Free plan: private repositories cannot be protected | AR-3 |
| F-6 | `FLEET_AUDIT_TOKEN` may be a personal token | R6 |
| F-7 | The templates' `production` environment still allows branches `development` and `v*` | R10 |

## How the inventory was gathered

Read-only GitHub REST and GraphQL calls (`orgs/AtyaLibraries`, members, invitations, teams, repositories, environments and their protection rules, Actions secret and variable names per repository, branch protection, rulesets, Pages) and the public nuget.org search index (owners per package). No secret value was requested or recorded, and no setting was changed.
