# Deferred triage (2026-12-09)

Status: Approved by the owner as recommended and applied on 2026-12-09 (board Status, labels and issue state changed by the Coordinator's worker).

## Why now

PLAN-V2 deferred these items with one shared trigger: "revisit when the reference API (ATYA-075) or an external adopter needs it". That trigger has now fired:
- ATYA-075 is Done. The golden API and worker are in `Atya/reference/`.
- ATYA-148 has shipped (`Atya.Governance.Testing` 1.2.0).
- ATYA-153 is in progress (`Atya.Application.Idempotency.PostgreSql` is on `main`).
- Atya.Admin is a real adopter, with Steps 0–8 done.

This triage covers every Project 5 item with Status **Deferred**: 57 items, as of the `gh project item-list 5` run on 2026-12-09. Each item was read against its issue and the current state of `AtyaLibraries/Atya` `main` (`fc4a8e6`).

How the recommendations were made:
- **KEEP** means still worth doing. It names a concrete trigger (an adopter need, a release it folds into, or a gate) and an effort: S (under 1 day), M (1–3 days) or L (over 3 days).
- **REJECT** means obsolete after ADR-13/ADR-14 (single `main`, monorepo), the reference app, ATYA-148 or ATYA-153, superseded, already delivered, or not worth it for a one-maintainer fleet.
- New capability demand no longer needs parked issues. It enters through the new-package admission issue form agreed in ATYA-075 (decision D4).
- Rejected items follow the PLAN-V2 convention: Status Rejected, the `status:rejected` label, and a link to this document.

## Totals

| | Count |
|---|---|
| Deferred items triaged | **57** |
| KEEP | **25** (S 12, M 12, L 1) |
| REJECT | **32**, of which 1 (ATYA-045) is already delivered: close it as **Done**, not Rejected |

## Summary table

| ATYA | Title | Rec. | Reason | Effort |
|---|---|---|---|---|
| 003 | Repair the release graph: tree parity, tag ancestry, MinVer provenance | REJECT | Obsolete: there is a single `main` (ADR-13), the monorepo imported each history (ADR-14) and the old repositories are archived. No merge-back lineage is left to repair. The ADR-09 revisit is ATYA-154. | |
| 004 | Reconcile the constitution with the live portfolio and roadmap | REJECT | Constitution 3.0.0 (platform#130) is merged. The roadmap capabilities it was to reconcile are rejected below and now enter through the admission form. | |
| 009 | Define the framework-neutral versioned HTTP error/validation wire contract | REJECT | Superseded by ATYA-148's executable golden fixture (`ValidationWireSchema`). The remaining unification is ATYA-052. | |
| 012 | Decide OpenTelemetry package decomposition from adopter evidence | REJECT | The task needs evidence from at least two adopters, which does not exist. Reopen through the admission form if a split is ever asked for. | |
| 020 | Enforce release-path authorization controls (solo-adapted) | REJECT | Superseded by publisher#18 (restore required reviewers on `production`) and ATYA-151. Track the control there. | |
| 025 | CodeQuality overhaul: modern analyzers, async rules, packed verification, charter | KEEP | Narrowed to CA2007, packed-analyzer fixtures and a charter. It also lets the UiAutomation template drop `NoWarn AD0001` (rule 4). | M |
| 027 | Add self-tests for reusable workflows and composite actions | REJECT | `github-workflows` is archived. The monorepo has one CI workflow that every PR exercises. | |
| 029 | Restore release-notes/tag/NuGet/API-baseline traceability | REJECT | The system of record is now the tag plus the publisher's sealed bundle and attestation (`RELEASING.md`). The gaps in the old repositories are historical and those repositories are archived. | |
| 030 | Build Atya.Build.Sdk conformance fixtures (archetype-aware) | REJECT | Monorepo CI builds, tests and packs every package with validation on each PR, which acts as a standing fixture. Reopen on an SDK regression that CI missed. | |
| 032 | Define and verify dependency-range and packed-nuspec policy | KEEP | A packed-graph check, merged with 147. The PostgreSql adapters shipped 1.0.0 on 2026-12-09 without it, so do it now. | M |
| 033 | Standardize review-time PublicAPI governance | REJECT | Package validation against the last published version already fails a breaking change in CI. Checked-in API files are review overhead for one maintainer. | |
| 034 | Repair dependency-matrix ↔ csproj drift and machine-check it | KEEP | `ecosystem.json` `allowedDependencies` still holds the pre-3.0 edges, and ATYA-153 adds new ones. One script in monorepo CI would catch this. | S |
| 036 | Fix build-pack-nuget for root-csproj template packs | REJECT | `github-workflows` is archived. Templates release through the central publisher with an explicit `package_project`. | |
| 037 | Reusable CI: multi-test-project support, NuGet cache, drop legacy input | REJECT | `github-workflows` is archived. Monorepo CI already runs several test projects per package with locked restore. | |
| 038 | Repair the CLI: archetype-aware scanning, real coverage, fail-safe checks; release | REJECT | Its fleet-scanning model of 37 repositories is obsolete after ADR-14. Whether `Atya.Tooling.Cli` keeps a purpose is an owner question (see Owner flags). | |
| 039 | Replace platform drift JavaScript with CLI fleet audits | REJECT | There is no cross-repository drift in a monorepo. The one check still needed (matrix against csproj) moves into 034. | |
| 040 | Make the public site truthful, reproducible, and auto-deployed | KEEP | The catalog must reflect the monorepo and publisher releases, with automated refresh. Actions pinning is already done (site PR #10). | M |
| 041 | Add site schema, component, accessibility, and link tests | REJECT | Too much overhead for a static catalog site. The CI build from 040 is enough. | |
| 043 | Add async Result combinators | KEEP | A real ergonomic gap: async chaining is manual in the reference app and in Atya.Admin. It is an additive Results minor release. | S |
| 044 | Define the Result serialization stance | KEEP | Write down that `Error` is a wire value and `Result` is not, and ship the `Error` converter here, since 048 is rejected. The Idempotency provider already uses its own envelope. | S |
| 045 | Add transport-relevant ErrorKinds (Unavailable, Timeout, TooManyRequests) | REJECT | **Already delivered:** Results 1.2.0 has `Unavailable = 7`, `Timeout = 8` and `TooManyRequests = 9`, and ProblemDetails and Client 2.0.0 map them. Close as Done with that evidence. | |
| 046 | Harden Primitives invariants and StronglyTypedId serialization | KEEP | `init` setters bypassing constructor guards is a correctness bug, and the reference API composes Primitives. Obsolete in 1.x, remove in 2.0. | M |
| 048 | Add a source-generation and AOT-safe serialization path | REJECT | There is no NativeAOT adopter. The `Error` converter moves to 044. Reopen together with 072 when AOT is needed. | |
| 050 | Complete Guards numeric coverage via generic math | REJECT | The generic BCL throw helpers (`ArgumentOutOfRangeException.ThrowIfNegative<T>` and others) cover it, and nobody has asked for it. | |
| 051 | Make Governance.Testing fakes implement real contracts | KEEP | Rescoped: `FakeClock` targets the retired `IClock`, so obsolete it in favour of `FakeTimeProvider`. Obsolete the ownerless `FakeCurrentUser`. Align `FakeCorrelationIdAccessor` with Tracing. | S |
| 052 | Migrate Validation, ProblemDetails, and Client to the one validation schema | KEEP | **Rescoped, because the premise is wrong.** Http.Client 2.0.0 already reads both shapes (ATYA-148 proved it). What remains is aligning the exception path's *wire shape* with the golden map (flipping 148's characterization test) and the attempted-values policy. | M |
| 054 | Exceptions: default error codes, validated items, metadata policy | KEEP | Null default codes break the `atya.{area}.{name}.{error}` convention. Additive change in the next Exceptions minor. Drop the 052 dependency. | S |
| 056 | Http.Client ergonomics: verb conveniences, propagation, ErrorKind map | KEEP | Rescoped to verb conveniences only. Correlation propagation (`CorrelationPropagationHandler`) and the ErrorKind map shipped in Client 2.0.0. | S |
| 059 | Evolve Messaging.Abstractions for stable, durable contracts | REJECT | Outbox 2.0 owns contract identity and schema version. Delivery semantics belong with the admission of a first broker adapter, and none is planned. | |
| 060 | Define Messaging.InMemory semantics and bound its history | KEEP | `PublishedMessages` is an unbounded `List` (verified), and the reference worker runs the bus in a long-lived host. | M |
| 063 | Mediator pipeline behaviors | KEEP | It is the MediatR-migration lever Mediator exists for. The reference app shows it is not needed for the golden path. | M |
| 064 | Mediator notifications: feature or ratified non-goal | REJECT | The issue's own default outcome is a non-goal. Record one README paragraph (fan-out through Messaging.InMemory) with 063 or the next Mediator release. | |
| 066 | Normalize Observation and OpenTelemetry options exactly once | KEEP | A correctness bug (configure callbacks run twice, so identities can diverge). It is a prerequisite for 067 and 068. | M |
| 067 | OpenTelemetry: remove silent options, add production controls | KEEP | Toggles that silently do nothing, and duplicated sensitive SQL, are correctness and privacy problems for the first production exporter. | M |
| 068 | Define the shared telemetry semantic and cardinality policy | KEEP | A short policy with checks. It is the prerequisite for 070 (the caveat accepted in ATYA-075). | S |
| 070 | Reduce Metrics hot-path allocations and unsafe cardinality defaults | KEEP | Accepted as a caveat in ATYA-075. Fix it before a production adopter exports metrics. | M |
| 071 | Make Logging's factory and scope API truthful | KEEP | The registered `ILogScopeStateFactory` is bypassed, a correctness bug. Small fix in the next Logging release. | S |
| 072 | AOT/trim readiness for the Foundation wave | REJECT | There is no NativeAOT adopter. Reopen on demand. | |
| 073 | Fleet README/documentation uplift with executable checks | KEEP | READMEs are the public face. Fold the work into each package's next release train, with no docs-only releases. | M |
| 074 | Publish the starter-stack guides | REJECT | Superseded by the reference app and the ATYA-API-TEMPLATE spec (ATYA-075 D3). | |
| 076 | Verify the NuGet template from its packed artifact | KEEP | Template CI still installs from source, not from the `.nupkg`. Fix it before the next NuGet template release. | S |
| 077 | Make UiAutomation profile options real or remove them | KEEP | The released template advertises options it ignores. Also fold in 078's "hide multi-actor APIs" and remove `NoWarn AD0001` once 025 lands. | M |
| 078 | Make UI actor leasing fair, atomic, fenced, and outcome-aware | REJECT | No adopter uses multi-actor runs. Hiding those APIs folds into 077. Reopen on demand. | |
| 079 | Deliver atya-api and atya-microservice templates from the golden compositions | KEEP | This is the PLAN-V2 deliverable after 075 and 153. The Admin Platform template also waits on it. It absorbs 119. | L |
| 080 | Deliver the API-automation and integration-test templates | REJECT | The reference app's tests already show the pattern, and there is no adopter. Reopen after 079 ships if someone asks. | |
| 081 | atya-api-gateway: decision, then (maybe) template | REJECT | No demand evidence, and YARP is Microsoft's. Use the admission form. | |
| 082 | CLI atya new + automated repo onboarding | REJECT | In the monorepo a new package is a folder, a `.slnf` file and a catalog row, not a repository. Admission goes through the form. | |
| 083 | OpenAPI: admission decision and delivery from the reference API | REJECT | No adopter. It can be template content inside 079, and a package would go through the admission form. | |
| 085 | Resolve exception and audit middleware without duplicating Web.Middleware | REJECT | The exception part shipped in Middleware and ProblemDetails 2.0. Audit middleware is only for a named adopter, through the admission form. | |
| 086 | Evaluate a provider-neutral OpenFeature integration | REJECT | No adopter; template content by default. Use the admission form. | |
| 087 | Define the multitenancy isolation model before any package | REJECT | No adopter, and the Admin MVP is single-tenant. Use the admission form. | |
| 088 | Prove SignalR integration as a distinct transport adapter (or template content) | REJECT | No adopter. Use the admission form. | |
| 106 | Coordinate and verify release-lineage discrepancy recovery | REJECT | Obsolete for the same reasons as 003 (ADR-13, ADR-14, archived repositories). | |
| 107 | Remediate or accept every security and dependency alert | KEEP | A one-time triage of alerts in the **active** repositories only: Atya, publisher, platform, the two templates and Atya.Admin. Do it in the final CI/CD window next to publisher#18. | S |
| 119 | Define and adversarially test the golden template security baseline | REJECT | Fold it into 079's acceptance criteria instead of a separate task. The 5xx and health secrecy tests already exist in the reference app. | |
| 137 | Adopt Foundation.Serialization fleet-wide and remove DictionaryKeyPolicy camelCasing | KEEP | Rescoped: the dictionary-key part shipped (Atya#43). Four sites still build their own Web options: the ProblemDetails handler, the HealthChecks writer, and the Client options and mapper. Needs three matrix edges. | S |
| 147 | Add a non-web consumer conformance gate to the fleet audit | KEEP | Merge it with 032 into one packed-graph check: no forbidden `FrameworkReference` per archetype. The new adapters shipped 1.0.0 on 2026-12-09 without it, so do it now. | S |

## Keeps grouped by trigger

| Trigger | Items | Effort |
|---|---|---|
| **Now (the adapters shipped 1.0.0 on 2026-12-09 without these checks)** | 034 (matrix vs csproj check), 032 + 147 (one packed-graph check, non-web leak gate) | S, M, S |
| **ATYA-153 Done (PLAN-V2 gate) and the owner's go** | 079 atya-api and atya-microservice templates (absorbs 119) | L |
| **Reference app evidence (fired)** | 060 InMemory bounded history and semantics | M |
| **Atya.Admin as named adopter** (production OTel export, React frontend reading ProblemDetails) | 052 (rescoped wire-shape unification), 066 → 067 (options once, then production controls), 068 → 070 (policy, then Metrics) | M, M, M, S, M |
| **Next release of the owning package** (fold in; no release only for this) | 043 Results, 044 Results, 046 Primitives (major), 054 Exceptions, 051 Governance.Testing, 056 Http.Client, 071 Logging, 137 ProblemDetails, HealthChecks and Client, 073 READMEs per package, 025 CodeQuality | S, S, M, S, S, S, S, S, M, M |
| **Next template release** | 076 NuGet template (verify from the packed artifact), 077 UiAutomation (options, multi-actor hiding, `NoWarn` removal after 025) | S, M |
| **First MediatR-migration adopter** | 063 pipeline behaviors (record 064 as a non-goal in the README with it) | M |
| **Final CI/CD setup (publisher#18 window)** | 107 alert triage (active repositories) | S |
| **Public face after the monorepo move** | 040 site truthful and auto-deployed | M |

## The items you asked about

- **ATYA-052 (premise wrong): KEEP, rescoped.** The issue says the client parses only the object shape. ATYA-148 (Atya#39, `ValidationWireContract*`) proved that Http.Client 2.0.0's `ProblemErrorMapper.ReadDetails` reads the array too and rebuilds every detail. What remains is server-side:
  - make the exception path write the same `errors` map as the Result path, flipping 148's characterization test (148's comment already asks for this)
  - add the attempted-values policy
  - drop the stale ATYA-009 dependency
  - the trigger is Atya.Admin's React frontend, a non-Atya client that would otherwise handle two shapes, or the next ProblemDetails major
  - changing the exception path's wire shape is a breaking wire change, so it ships in a ProblemDetails major or behind an opt-in
- **ATYA-137: KEEP S, rescoped.** The `DictionaryKeyPolicy` part shipped in Atya#43 (`AtyaJsonDefaults`). Four sites still use `new JsonSerializerOptions(JsonSerializerDefaults.Web)`:
  - `AtyaProblemDetailsExceptionHandler`
  - `AtyaHealthCheckResponseWriter`
  - `AtyaHttpClientOptions`
  - `ProblemErrorMapper`

  Adopting Serialization there needs three matrix edges (ProblemDetails, HealthChecks and Client → Foundation.Serialization) in a Constitution amendment. Note the board drift: the issue's own comment moved it to NEXT: FIXES, but its Status is Deferred.
- **Atya.Roadmap#95–97 (moved from github-workflows): all REJECT.**
  - #95 is ATYA-027, workflow self-tests.
  - #96 is ATYA-036, build-pack-nuget for root-csproj template packs.
  - #97 is ATYA-037, reusable-CI multi-test-project support.

  `github-workflows` is archived (ADR-14). The monorepo has its own CI, and templates release through the central publisher, which takes an explicit `package_project`, so the NETSDK1004 workaround is moot. If actionlint is wanted, it is one step in `Atya/.github/workflows/ci.yml`, not a task.
- **publisher#18-related items:**
  - **ATYA-020 REJECT**, superseded by publisher#18 (restore required reviewers when the NEXT: FIXES lane ends) and ATYA-151.
  - **ATYA-107 KEEP S**, done in the same final CI/CD window, scoped to active repositories.
  - **ATYA-106 REJECT** (release lineage, which depended on 020), obsolete after ADR-13/ADR-14.

## Owner flags

- **ATYA-038 / 082 (CLI):** rejecting the tasks does not drop the package. `Atya.Tooling.Cli` (lifecycle `build`, v0.3.0) has lost its fleet-scanning purpose. Retiring it would remove a published package, which is the owner's decision. Recommendation: decide whether a monorepo `doctor` is wanted. If not, deprecate the CLI.
- **ATYA-137** needs Constitution matrix edges, as above.
- **ATYA-045** should be closed as **Done**, not Rejected (delivered in Results 1.2.0).
- **Board hygiene for the KEEPs:** clear the stale hard dependencies on rejected items when they are re-activated. For example, 054 drops 052 and 026, 052 drops 009, and 025 drops 002. No change has been made here.
