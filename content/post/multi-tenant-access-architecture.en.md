---
title: "Access Control Architecture for Multi-Tenant SaaS: Subject Capability Codes, Data Scopes, and Catalog-Driven Configuration"
date: 2026-12-27T00:00:00+08:00
description: "The hard part of access control in multi-tenant B2B SaaS is not authenticating a request; it is keeping tenant and industry variation, permission combinatorics, and cross-module consistency under one rule. This article describes a platform kernel that collapses interface domains, business subjects, capability coordinates, data scopes, platform catalogs, and related reads into a single evaluation, and how architecture guards and contract tests keep that design from drifting."
categories:
  - Architecture & Security
tags:
  - Multi-Tenancy
  - Authorization Model
  - Access Control
  - Capability Codes
  - Catalog-Driven
  - Architecture Governance
toc: true
---

> This is an access-control architecture note, scoped to multi-tenant, multi-role, multi-subject B2B SaaS platforms. The figures come from the current code baseline of one working implementation; organization names, customer details, and deployment topology are omitted. The subject is kernel mechanism and boundary, not how authorization is written inside a single business feature.

The conclusion first: **the hard part of access control in multi-tenant SaaS is not authenticating a single call; it is collapsing "who can see what" into one evaluation that is decidable, checkable, and regression-verifiable.** The implementation is a combination of three things: 1) a capability coordinate of subject type × action that folds 13 interface domains and 12 business subject types into 87 capability coordinates and 101 permission items, evaluated by a single authorizer and denied by default; 2) tenant and industry variation delegated to database catalogs, where 61 catalog records, 19 functional units, 2 industry solutions, and 8 panel records drive menus, routes, page mounts, and tenant parameters — no release required for a new industry; 3) rules frozen by 6 backend architecture guards, 18 frontend static guards, and 2,910 backend automated tests, so the design intent does not drift with iteration.

## 1. Problems and Design Principles

The shared constraints of an enterprise multi-tenant platform cluster in four places: tenant and industry variation, permission combinatorics, cross-module consistency, and long-term evolution. None of them is an implementation problem of a single feature; each is a consistency contract between features. Left in review comments or verbal agreements, those contracts distort as soon as scale grows.

### 1. Four shared problems

| Problem | Manifestation | Consequence when left to business code |
|---|---|---|
| Tenant and industry variation | Tenants subscribe to different functional units; industries demand different fields, approval flows, and parameter semantics | Conditionals scatter everywhere and feature combinations spiral |
| Permission combinatorics | Authorizable objects are not only accounts and departments; customers, opportunities, contracts, and payment requests are authorized too | Rules degrade into an unauditable set of exceptions |
| Cross-module consistency | New endpoints miss permission wiring; menus, buttons, and routes each implement their own checks | Backend denies while frontend still renders, or frontend hides while the endpoint stays directly reachable |
| Long-term evolution | Documents and verbal agreements cannot stop rule drift | The design intent is gone within a few iterations |

### 2. Six design principles

Six principles follow from those problems; each has a concrete mechanism later in this article rather than a statement of intent.

| Principle | Meaning | Mechanism |
|---|---|---|
| Single source of truth | One authoritative definition and one evaluation entry per rule | Subject capability authorizer, frontend access evaluator, database catalogs |
| Deny by default | Ungranted endpoints, actions, and page mounts are rejected | Always-on capability guard, failed mount hides the page, extension resolver defaults to deny |
| Catalog-driven | Volatile business configuration lives in database catalogs, not in code | Platform catalog, tenant functional units, industry solutions, panel catalog |
| Contract first | Frontend and backend share field, enum, pagination, and error-code contracts | Contract alignment guard, unified rejection codes, unified permission-code normalization |
| Guards as code | Executable checks replace verbal conventions | 6 backend architecture guards, 18 frontend static guards, architecture baseline |
| Reversible change | New capabilities ship behind switches and are observed before rollout | Chained-read switch, dual token formats, static catalog baseline fallback |

### 3. Criterion: deny by default and single evaluation

<u>OWASP API Security Top 10 2023 API5 (Broken Function Level Authorization) recommends enforcing a deny-all default that requires explicit grants and keeping a consistent, easy-to-analyze authorization module</u><sup>[1]</sup>. The platform applies the same criterion: authorization comes from one evaluation entry only, and anything not explicitly granted — endpoint, action, or page mount — is rejected. Exceptions never exist as role special-casing in code; they exist only as auditable capability codes and data-scope configuration.

The criterion binds both ends. The backend relies on one authorization kernel and one path inventory; the frontend relies on one access evaluation function, and a convergence guard reconciles them rule by rule so the two sides cannot drift apart.

## 2. Identity, Capability Codes, and Data Scopes

Identity and permissions are preconditions for every business domain. The platform centralizes authentication, tokens, permission snapshots, and rejection semantics in the kernel, so business code never parses tokens or assembles role checks on its own. Figure 1 shows the layering: the gateway handles protocol and token entry, application orchestration assembles authorization context, the engine kernel supplies shared capabilities, and business modules carry domain logic.

![Figure 1. Multi-tenant SaaS layering: the engine kernel absorbs shared constraints, business domains implement domain flows only](/images/multi-tenant-access-layers.png)

### 1. Token formats and the session permission set

Login is OAuth2 / OIDC based, and the access token format is configured per client: a self-contained token (SELF_CONTAINED, a JWT) is bulky but lets external systems verify it offline; an opaque token (REFERENCE) is small and lets the server control it immediately. The resource server normalizes both formats into one session permission set. Business domains program against capability codes and never observe the token format.

<u>RFC 7662 defines OAuth 2.0 Token Introspection: a resource server queries the authorization server for token state and metadata instead of requiring a readable assertion inside the token</u><sup>[2]</sup>. That is exactly how an opaque token is validated, and it determines something the frontend cannot assume away: permission codes are not necessarily decodable locally. The platform keeps the frontend agnostic to token format. A self-contained token is decoded from its claims as a fast path; for an opaque token, the profile endpoint returns the permission set held by the server, and the frontend feeds it through the same normalization function — strip the `SCOPE_` prefix, drop role and tenant markers, keep only capability codes containing a colon, deduplicate preserving order.

One real trap deserves calling out. If the frontend bakes in the assumption that permission codes always come from JWT claims, switching a client to opaque tokens makes local decoding fail, the permission set is permanently empty, and since page mounts deny by default, whole features disappear with no error message. The fix is not to relax deny-by-default but to add the server-side source, and to make the first navigation of the route guard wait for that backfill when the permission set is empty and the profile has not loaded yet, so the first screen is not misjudged.

### 2. Subject capability coordinates and a single criterion

<u>NIST SP 800-162 describes an attribute-based access control (ABAC) decision as the evaluation of four attribute categories: subject, object, operation, and environment</u><sup>[3]</sup>. The platform lands that model on business subjects: the origin of the permission system is not a URL but "who performs which action on which business subject". Accordingly, endpoints fall into 13 interface domains claiming 15 top-level URL path segments, 12 business subject types are modeled, and subject actions are abstracted into 87 capability coordinates. There are 80 endpoint declarations — 46 direct and 34 module-owned — and permission items fall into four classes totaling 101.

| Permission class | Count | Purpose |
|---|---|---|
| Subject capability (SUBJECT) | 87 | Capability coordinates on business subjects, granted as capability codes |
| Module entry (MODULE_ENTRY) | 10 | Entry permission for tenant functional units |
| Platform resource (PLATFORM_RESOURCE) | 3 | Access control for platform-level resources |
| General (GENERAL) | 1 | Endpoints available to any authenticated user |
| Total | 101 | All permission items managed by one authorization model |

Evaluation concentrates in a single subject capability authorizer that recognizes exactly four kinds of grants: direct capability codes, path-derived capability codes, the platform administration code, and the analytics read-only code. Three constraints are non-negotiable: 1) module permission codes are no longer a fallback for subject capabilities; 2) the platform administrator criterion is a capability code, not a super-role; 3) the subject capability guard is always on, with no switch and no shadow mode, and a missing code always returns 40305. The assignable permission classes per role template converge accordingly: system roles may only assign platform resources, module entries, and general items, while position, position-template, and custom roles may also assign subject capabilities.

### 3. Five rejection semantics

Failure reasons are distinguished by five stable business codes, so the frontend can decide whether to re-authenticate, prompt for subscription, lock out, or degrade silently; error handling no longer depends on the specific endpoint or on HTTP error pages.

| Code | Meaning | Frontend handling |
|---|---|---|
| 40101 | Unauthorized access or unregistered endpoint | Redirect to login or report no access |
| 40302 | Tenant has not subscribed to the required module | Prompt that the feature is not enabled and block direct route access |
| 40303 | Tenant is locked | Show a modal and sign out |
| 40304 | Authenticated but not entitled to the target resource | Return a sanitized empty shell so resource existence cannot be probed |
| 40305 | Missing subject capability code | Report no permission and keep the current context |

For a missing capability, for example, the HTTP status is 200 and the business code is 40305, with a uniform body that the frontend handles centrally:

```json
{"code": 40305, "message": "You do not have permission to perform this operation", "data": null}
```

Figure 2 shows the full decision order for a protected request: session, feature subscription, capability code, and data scope converge layer by layer, and any failing layer rejects early before business logic runs.

![Figure 2. Decision order of a request and the two sources of the session permission set](/images/access-decision-pipeline.png)

### 4. Roles, position templates, and data-scope resolution

Roles aggregate permission codes; data scope constrains which data the same permission can see. Data scope is declared per subject type and can be overridden per role or position template; without an override it falls back to the role default. Resolution follows a fixed precedence into a single entry point.

| Priority | Source | Note |
|---|---|---|
| 1 | Department override | Finest-grained organizational exception |
| 2 | Custom role, subject-level | Role override for one subject type |
| 3 | Custom role default | Default data scope at role level |
| 4 | Position template, subject-level | Subject-level override on the template |
| 5 | Position template default | Default data scope of the template |
| 6 | Position level default | Fallback level |

Two engineering details: when an account holds several custom roles, the widest data scope among them wins, which fits multi-post assignments; resolution errors are swallowed and fall back safely — better to see less than to widen visibility. The authorization UI is one configuration drawer: the top sets the role's default data scope, the subject tree offers overrides only on subject rows, and saving submits permissions and data scopes in parallel, so two separate screens cannot diverge. Platform pages open data scope only for position templates, and the template that defaults to everyone stays at "all" and cannot be edited.

## 3. Catalog-Driven Configuration, Related Reads, and Frontend Consistency

If industry variation lives in code, every customer request requires development and a release. The platform puts volatile metadata into database catalogs loaded as a runtime snapshot at startup and consumed by both ends; it collapses the least controllable area — reading related data — into an explicitly registered, uniformly authorized SPI; and it makes the frontend execute the very same rules through the same evaluation kernel.

### 1. Platform catalog: defined once, consumed twice

The platform catalog currently holds 61 records across five metadata types — approval types, business lines, data-scope domains, tenant parameter categories, and tenant parameters. It is loaded in full at startup, and a load failure blocks startup so the system never runs on half a configuration.

| Catalog type | Count | Purpose |
|---|---|---|
| Approval type (AUDIT_TYPE) | 23 | Runtime override of label, owning module, ordering, and landing page |
| Business line (BUSINESS_LINE) | 6 | Business-line dictionary and presentation semantics |
| Data-scope domain (DATA_SCOPE_DOMAIN) | 3 | Domain partitioning for data scope |
| Tenant setting category (TENANT_SETTING_CATEGORY) | 8 | Grouping order and titles on the settings page |
| Tenant setting (TENANT_SETTING) | 21 | Parameter key, default, validation, rendering |
| Total | 61 | Served by one catalog endpoint, shared by both ends |

The frontend ships a static baseline: when the catalog endpoint succeeds, the database wins at runtime; when it flaps, the baseline takes over so pages do not fail wholesale. Adding a tenant parameter or an approval type means maintaining catalog rows only — no SQL change, no frontend page change.

### 2. Tenant features, industry solutions, and panel catalog

Subscribable features are described by functional units, 19 of them today; the platform offers 2 industry solutions and 8 panel records carrying each panel's route module, icon, landing path, lock flag, and personal flag. An industry solution selects functional units, functional units determine panel visibility, and panels constrain page mounts.

The three-level structure takes effect in four places from one dataset: menus and navigation are clipped by the access evaluator; the route guard blocks direct access to unsubscribed features; the page mount layer renders or refuses by the same kernel; and the backend backs it with a feature filter guard returning 40302 for unsubscribed modules. The two ends close the loop, so there is no state where only the frontend hides or only the backend blocks.

### 3. Related-read SPI and chained traversal

The same contract reappears on customer, opportunity, and finance pages. If each page implemented its own query and authorization, endpoint count, field semantics, and leak risk would all grow together. The platform collapses related reads into an explicitly registered SPI: each business domain implements it per target subject type, with 9 resource implementations today (3 each for finance, supply chain, and administration), each delegating to the domain's existing services and queries rather than re-projecting fields in the related-read layer.

The related-read service itself does only four things — target addressing, permission check, parent access check, and ownership assertion — and then delegates. <u>OWASP API1:2023 lists accessing another party's data by object identifier as Broken Object Level Authorization</u><sup>[4]</sup>, and the parent check and ownership assertion map directly onto that channel: the caller must be able to see the parent object, and the target must actually belong to that parent; missing either one rejects.

| Dimension | Value | Note |
|---|---|---|
| Resource implementations | 9 | 3 each for finance, supply chain, administration; delegate to existing services |
| Related-read endpoints | 40 | 34 single-hop endpoints plus 6 chain templates |
| Read semantics | 2 | SUMMARY list only; DETAIL list plus detail; out-of-scope reads return one fixed message |
| Whitelisted chain edges | 9 | Only explicitly declared edges may propagate |
| Chain templates | 6 | Reuse the first-hop path capability code |
| Max chain depth | 5 | Page sizes fixed at 1, 20, 50 |

Chained traversal is fenced by four rules: 1) every hop checks three conditions — DETAIL relationship semantics, propagation allowed, ownership asserted; 2) intermediate node details are never loaded and intermediate subject data scopes are never stacked, so authorization rests on the root permission and per-hop ownership only; 3) a visited set prevents cycles, and the audit trail marks the chained origin; 4) the capability sits behind a switch per environment, off by default in code, while the mapping is always registered so endpoint scanning and the authorization matrix stay complete even with the switch off.

### 4. Frontend access clipping and contract alignment

Backend rules only hold when the frontend executes them identically. Menus, buttons, direct route access, and page mounts all call one access evaluation function with per-scenario semantics: navigation and menus may degrade to allow when the state is unknown, page mounts deny by default, and an in-flight request never flips to a wrong denial or allowance. Page extension follows the same gate evaluation: the kernel defines mount points, extension slots, and extension tabs; order, finance, and payment-request tabs on the customer detail page plug in as contributions, and host pages neither know the concrete module nor hard-code module or capability checks, which a dedicated guard verifies. The extension resolver denies everything when no configuration is injected.

API contracts are guarded by machine checks covering eleven rule families: enums match backend dictionary keys, enum names are bound, page size never exceeds 200, oversized paging is banned, table fields must hit backend fields, deprecated fields are rejected, frontend module codes must exist in the catalog, data-status enums agree, business-code constants agree, internal security paths must not be called, and so on. The scan covers 676 frontend source files, 91 backend dictionary keys, and 19 functional units; contract drift fails before commit instead of surfacing after release.

## 4. Engineering Governance and Boundaries

Good architecture needs governance to stay true. The platform splits quality requirements into executable guards, tests, and baselines: deterioration in any dimension fails the build or trips the baseline.

### 1. Four quality lines

| Line | Mechanism | Current constraint |
|---|---|---|
| Architecture boundary | 6 backend architecture guards | Layering direction, architecture baseline, controller data access, audit write paths, SQL layout, subject capability coverage all pass |
| Backend behavior | Full unit tests plus formatting gate | 2,910 tests with 0 failures; formatting check with 0 violations |
| Frontend static quality | 18 static guards, type check, production build | Type-error baseline at 0; contract alignment and access convergence guards pass |
| Runtime consistency | Catalog startup load, authorization matrix snapshot, unified rejection codes | Load failure blocks startup; missing capability always 40305 |

Of the tests, 40 depend on an external database and skip automatically when none is available; the rest run locally. Cross-cutting needs such as command deduplication use distributed reservation keys over four dimensions — tenant, user, class, and parameters — and degrade to local deduplication when the cache fails, never blocking the main flow.

### 2. Key trade-offs

| Decision | Choice | Cost and mitigation |
|---|---|---|
| Deployment shape | Modular monolith with clear module boundaries, split-ready | Needs continuous guarding against boundary crossing; guards and baselines provide it |
| Token formats | Opaque and self-contained, configurable per client | No claims in opaque tokens; the profile endpoint returns the normalized permission set |
| Configuration | Database catalogs with startup load plus static baseline | Catalogs need governance and cache invalidation; load failure blocks startup |
| Related reads | Explicit SPI registration plus chain whitelist | New subjects must register and cover; the return is determinism and auditability |
| Frontend gates | Page mounts deny by default; only navigation may degrade | Contracts must share one source; convergence and contract guards enforce it |

### 3. Applicability boundaries

This scheme suits medium-to-large B2B SaaS platforms that are multi-tenant, multi-role, multi-subject, and need configurable feature boundaries per industry and customer. It asks for a platform-maintenance mindset and sustained investment in catalog governance and guard upkeep. For single-tenant, lightweight tools, modularity and catalog machinery add unnecessary complexity and can be trimmed. The platform is currently a modular monolith, which suits small teams well; as domains and teams grow, it can be split gradually along the engine boundaries already defined.

## Closing

The point most worth singling out is that the origin of the permission system moves from the URL to subject × action: a URL is only a carrier, while the capability coordinate is the object of authorization and audit. Around that origin, deny-by-default turns from a principle into a machine-decidable mechanism, catalogs move tenant and industry variation from code into data, related reads collapse scattered queries into one registered capability with per-hop assertions, and guards plus contract checks turn conventions into build failures. The cost is three ongoing commitments — catalog governance, guard maintenance, and explicit registration. The return is consistent list/detail semantics, one evaluation shared by both ends, new domains inheriting isolation and authorization automatically, and properties that can be verified by regression.

## References

1. OWASP API Security Top 10 2023 · API5:2023 Broken Function Level Authorization (deny-all default with explicit grants, consistent and easy-to-analyze authorization module). https://owasp.org/API-Security/editions/2023/en/0xa5-broken-function-level-authorization/
2. RFC 7662 · OAuth 2.0 Token Introspection (querying token state and metadata for opaque tokens). https://www.rfc-editor.org/rfc/rfc7662
3. NIST SP 800-162 · Guide to Attribute Based Access Control (ABAC) Definition and Considerations (authorization evaluation over subject, object, operation, and environment attributes). https://csrc.nist.gov/pubs/sp/800/162/upd2/final
4. OWASP API Security Top 10 2023 · API1:2023 Broken Object Level Authorization (accessing another party's data by object identifier). https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/
