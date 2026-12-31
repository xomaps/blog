---
title: "From Single-Instance Delivery to Multi-Tenant SaaS: Where Variation Lives, Isolation Boundaries, and Configuration-Driven Evolution"
date: 2026-12-31T09:00:00+08:00
description: "A retrospective on how one outdoor-advertising spot management system evolved from single-instance delivery to multi-tenant SaaS: customer variation moved from deployment time to runtime, isolation shifted from developer discipline to framework mechanisms, and customization shifted from code releases to catalogs and parameters, while a modular monolith and a shared single-instance delivery line remain. These notes record mechanisms, layering, and trade-offs for reference."
categories:
  - Architecture & Security
tags:
  - Multi-Tenancy
  - SaaS
  - Architecture Evolution
  - Data Isolation
  - Catalog-Driven
  - Engineering Governance
toc: true
---

> These are evolution notes drawn from practice, scoped to the delivery-form changes of one outdoor-advertising spot management system. Customer information, deployment topology, pricing, and internal scale metrics are omitted. The mechanisms, layering, and trade-offs come from a concrete implementation, offered for reference rather than as a generic specification for every system.

The conclusion first: **the change from a monolith to SaaS is not a service split; it is a move of "customer variation" from deployment time to runtime.** The code stays a modular monolith, while variation is evaluated at runtime through tenant context, capability codes, data scopes, and database catalogs. Three consequences follow: 1) onboarding a customer changes from creating a branch and deploying a separate instance to provisioning a tenant and enabling functional units; 2) data isolation changes from business-code discipline to a mechanism enforced at the persistence layer; 3) customization changes from code changes and releases to catalog and parameter maintenance. The cost is three kinds of ongoing work — catalog governance, guard maintenance, and explicit registration — plus the need to cover implicit dependencies such as aspect ordering and token formats with probes and regression tests.

## 1. Starting Point and Evolution Path

### 1. The boundaries of the monolith

The early system was a conventional single-instance delivery: one codebase, one instance, one database. The backend was organized by technical responsibility into a platform foundation, company operations, industry business, and optional plugins; the web and mobile clients shared the same domain APIs, and customer variation was carried by site branches, with brand assets, environment configuration, and copy injected at build and deploy time. With a small customer base this shape was inexpensive: the deployment chain was short, and troubleshooting could return directly to single-instance logs and one database.

As the customer base grew, three structural tensions surfaced: 1) site branches diverged from the main codebase round after round, so a single defect fix had to be ported to multiple branches and version semantics became hard to align; 2) business thresholds were compile-time constants scattered across services, while each tenant had a different management rhythm, so changing one number required a release; 3) roles were laid out as a Cartesian product of department × seniority level, so every additional organizational dimension multiplied roles and authorization maintenance. None of these is a defect of any single feature; all follow from placing runtime customer variation at deployment time and in code.

### 2. Two delivery lines

The evolution did not end with the single-instance form being replaced. Two delivery lines branched from the same codebase: one kept converging on the single-instance shape, decoupling site identity from git branches so all sites shared one code baseline and all variation lived in configuration directories and brand injection; the other targeted shared applications and shared tables, placing customer variation in runtime tenant context and database catalogs.

| Dimension | Single-instance delivery | Multi-tenant SaaS |
|---|---|---|
| Where variation lives | Deployment-time environment config, build-time brand injection | Runtime tenant context, capability codes, data scopes, database catalogs |
| Instances and data | One instance and one database per site, with physical boundaries as isolation | Shared application and shared tables, logical isolation by tenant identifier |
| Action for a new customer | Copy site configuration, deploy separately | Provisioning orchestration, functional-unit subscription, tenant parameters |
| Code maintenance | Unified baseline, fixes published site by site | One baseline, one upgrade covers all tenants |
| Fit | Strong isolation, heavy customization, independent operations | High tenant density, continuous upgrade, unified operations |

The single-instance line also aligned its layering, guard scripts, and common defect fixes with the SaaS line, so both share domain code and engineering conventions while diverging only in the mechanism that carries variation. This trade-off lets customers with strong isolation requirements avoid the complexity of multi-tenant machinery, while preventing two codebases from drifting apart over time.

### 3. Stages and criteria

| Stage | Key change | Criterion |
|---|---|---|
| Start and business shaping | Core flows for spot resources, packages, placements, fieldwork, and reports running end to end | Business flows usable end to end |
| Layering convergence | Modules reorganized by technical responsibility and dependency direction, with layering guards | Zero cross-layer dependencies; violations fail the build |
| Site configuration | Site identity decoupled from branches; brands and copy moved into configuration directories | No site-specific customization in source; clean working tree after release |
| Tenants and isolation | Tenant identifiers introduced on shared tables, with read/write gates and probe regression | List queries and direct by-ID reads follow one consistent rule |
| Permissions and catalogs | Capability codes, data scopes, database catalogs, and frontend evaluation converge | Deny by default, one semantic source on both ends, configuration without releases |
| Delivery expansion | Multi-client delivery, plugin SPIs, AI and meta-tool exposure | Engine never depends back on plugins; AI permissions revalidated |

## 2. Data, Identity, and Tenant Lifecycle

### 1. Data isolation: from discipline to mechanism

Shared tables with a tenant identifier are one common pattern among multi-tenant database tenancy models. <u>In a shared database, store the tenant identifier in every table containing tenant-owned data, and propagate the authenticated user and tenant identity for each request</u><sup>[1]</sup>. Compared with one database per tenant, this lowers per-tenant cost and operational density, at the price of requiring both the application and the database to enforce isolation rather than relying on business code to append conditions one by one.

We split enforcement into three layers: 1) the entity layer declares a tenant filter and lifecycle listeners, and requires business entities to inherit a common tenant base; 2) the aspect layer uses signature-based pointcuts covering repository methods, service classes, and every component in service packages to enable the filter, eliminating silent loss of coverage when classes are renamed or packages move; 3) the criterion layer collapses "should this call be filtered" into one function that enables filtering only for a real tenant context, non-platform-admin calls, and calls not explicitly marked cross-tenant. Aspect ordering is an implicit dependency: <u>Spring's `@Order` controls advice ordering on the same join point</u><sup>[2]</sup>, and enabling the filter must happen inside an active transaction and persistence context; otherwise the entire isolation mechanism fails silently without an error.

The real boundary test is direct loading by primary key. <u>Hibernate's `@Filter` defines an enableable, parameterized query filter that applies to entity queries</u><sup>[3]</sup>, whereas direct loading by key does not take that path. The result is that list endpoints are fully isolated while detail endpoints can read another tenant's record by identifier, matching the risk channel described in <u>OWASP API1:2023, which lists data access using object identifiers as a broken object-level authorization defect</u><sup>[4]</sup>. The fix is not to add query conditions in business code but to move the read gate down to persistence lifecycle callbacks: <u>Jakarta Persistence defines `@PrePersist`, `@PreUpdate`, and `@PostLoad`, triggered before insert, before update, and after load</u><sup>[5]</sup>. The write gate overwrites the tenant identifier from the server-side context before insert and update and never trusts a caller-supplied value; the read gate checks the row's tenant ownership as the entity enters the persistence context and aborts loading on mismatch. An integration probe that loads another tenant's record by key then becomes the regression criterion: rerunning it after framework upgrades, transaction changes, or pointcut edits verifies that the channel remains closed.

The mechanism has explicit limits: native SQL, bulk DML, and asynchronous threads without a web context bypass the filter and must be narrowed to a filtered visible set or explicitly supplied with tenant context; direct database connections, batch jobs outside the application, and backup-restoration paths never enter the persistence context and belong to a separate security boundary. Stating the limits is closer to verifiable fact than claiming total isolation.

### 2. Identity forms and session context

Authentication is centralized on OAuth2 / OIDC, with access tokens available in self-contained or opaque form by client configuration. <u>RFC 7662 defines OAuth 2.0 Token Introspection: a resource server queries the authorization server for token status and metadata without requiring the token itself to carry readable claims</u><sup>[6]</sup>. That rules out assuming permission codes can always be decoded locally in the frontend. Our approach is transparent to token form: self-contained tokens take a claim-parsing fast path, while opaque tokens are returned as the server's current permission set by a profile endpoint; both sides pass through one normalization function before reaching the access evaluator, and the route guard waits for the set to be populated rather than misjudging the first render. Tenant identity is likewise determined solely by the login session, never by request headers or business parameters.

### 3. Tenant lifecycle and resource boundaries

Tenants move through registration, enterprise verification, suspension, restoration, renewal, extension, and cleanup as one lifecycle. Provisioning creates the tenant record, administrator account, company profile, default employees, role-template copies, and default functional units in one orchestration, with approval actions tied to tenant state. Hosted and private-deployment registration, heartbeats, and connectivity checks are exposed in the platform view, so the same platform capability serves hosted tenants and manages independently deployed instances.

Resource boundaries were rebuilt alongside tenantization: object storage moved from browser-direct endpoints to an authenticated proxy under a single external domain, with storage endpoints confined to the internal network; uploads count against storage, downloads against egress, and AI calls against token quotas, with layered limit responses and a recalculation entry. Business thresholds were split by nature: days and cadences tied to each tenant's management habits became tenant parameters declared in catalogs with defaults, types, bounds, and grouping, while limits imposed by third-party APIs or performance and rules governing the platform's own tenant management remained compile-time constants. Confusing the two has a concrete consequence: enlarging an external API's allowed time span produces an error that never mentions a misconfigured parameter.

## 3. Permissions, Catalogs, and Frontend Consistency

### 1. Moving the origin of permissions

<u>NIST SP 800-162 describes attribute-based access control (ABAC) as authorizing over subject, object, action, and environment attributes</u><sup>[7]</sup>. We moved the origin of the permission system from URLs to business subject type × action: endpoints are grouped by domain, authorizable objects map to business subject types, subject actions become capability coordinates and capability codes, and one authorizer evaluates them. <u>OWASP API5:2023 lists deny-by-default with explicit grants and a consistent, easy-to-analyze authorization module as protective measures</u><sup>[8]</sup>, which matches our criterion: the capability guard is always on, with no switch and no shadow mode; module permission codes never act as a fallback for subject capabilities; and platform administrator status is decided by a capability code rather than a super-role. Failure reasons are grouped into unified semantics so the frontend can decide whether to re-authenticate, prompt for subscription, lock and sign out, degrade quietly, or keep the current context, instead of relying on per-endpoint custom messages.

### 2. Roles and data scopes

Roles evolved from a department × level Cartesian product to a combination of position templates, custom roles, and subject capabilities. Data scopes are declared per subject type, can be overridden at the subject level by role or position template, and otherwise fall back to role defaults and job-level defaults. When an account holds multiple roles, the effective scope is the union across roles to accommodate concurrent duties; an undeclared inheritance mode or an evaluation exception falls back safely to an empty set, preferring under-display over widening visibility. Roles aggregate what one can do, data scopes constrain which records one can see under the same capability, and both align on the same subject-type coordinate so the two inventories cannot drift.

### 3. Catalog-driven configuration and feature subscription

Mutable business metadata is consolidated in database catalogs loaded fully at startup as a runtime snapshot; a load failure blocks startup rather than letting the system run on half a configuration. Catalogs cover audit types, business lines, data-scope domains, tenant-parameter groups, and parameter definitions, while the frontend keeps a static baseline to survive catalog endpoint jitter. Tenant functional units, industry solutions, and panel catalogs form a three-level structure: a solution determines its functional units, functional units determine panel visibility, and panels constrain page mounts. Menu trimming, direct route guards, page mounts, and backend feature filtering consume the same data, so there is no state in which only one side hides or blocks a capability. Adding a tenant parameter or audit type requires catalog data only, with no SQL or frontend page change. Feature subscription and audit enablement are independent, so "a tenant may use a module" is not bound to "documents in that module require approval."

### 4. Related reads and page extensions

When the same business object appears on multiple subject detail pages, implementing queries and authorization separately in each page multiplies endpoints, field semantics, and overreach risk. Related reads therefore converge on an explicitly registered SPI: each domain provides an implementation per target subject type and delegates to its existing services, while the related-read layer only performs target resolution, authorization, parent access checks, and ownership assertions. Chained traversal is off by default, checks relationship semantics and ownership at every hop, never loads intermediate details or accumulates intermediate data scopes, and uses a visited set with depth and page-size limits. Page extensions are defined by the kernel through mount points, extension slots, and contributed tabs; host pages neither know specific modules nor hardcode module or capability checks, which a dedicated static guard enforces, and the extension resolver denies everything when no configuration is injected.

## 4. Engineering Governance, Trade-offs, and Boundaries

### 1. Layering and dependency inversion

Layering moved from technical responsibility to industry generality: an engine foundation, company operations, industry business, AI capability, and plugin layers, plus an assembly layer. Dependency direction is mechanically checked by scripts, with any violation exiting non-zero; adding a new industry means creating a new industry directory that depends only on the engine and company operations layers, with the guard blocking cross-boundary references automatically. Cross-layer needs are handled by SPI dependency inversion — interfaces in the dependent party, implementations in the depended-on party — and read models shared by two or more modules sink into the underlying data module instead of adding direct module dependencies.

### 2. Write channel and audit framework

Write endpoints converge on one command channel, where a command VO's field set is the whitelist and fields are assigned explicitly, while tenant and audit fields are populated by the framework from the login session, structurally removing caller-supplied tenant identifiers. Reads, queries, and exports stay on query controllers to avoid imposing write-side constraints on the read side. Approval uses lightweight document flow with approver and approver-role configuration instead of a BPMN workflow engine: the manual approval steps are linear and shallow, with no subprocesses, and exclusive gateways plus parallel countersign groups cover the cases, while an independent engine would cost more in process-definition management, shared-transaction risk with the business database, and troubleshooting than it returns.

### 3. Multi-client delivery and AI exposure

Web, mobile, and mini-program delivery clients reuse the same backend domain capabilities; plugins are enabled by assembly, and the engine never depends back on them, so business-view endpoints are not registered when a plugin is absent while general login, binding, and subscription messaging continue to work. On the AI side, a small set of meta-tools exposes the system's APIs to external clients without stuffing a full endpoint inventory into model context; the server revalidates permission codes by role, and write capability is disabled by default, with tenant identity determined solely by the login session.

### 4. Key trade-offs

| Decision point | Choice | Cost and mitigation |
|---|---|---|
| Deployment shape | Modular monolith, keeping domain splitting optional | Requires ongoing guards against boundary violations; avoids microservice operations cost for now |
| Tenant density | Shared tables at high density with framework read/write gates | Isolation relies on mechanisms and probes; direct access and batch processing get separate boundaries |
| Variation carrier | Database catalogs plus tenant parameters, with a frontend static baseline | Catalog governance and cache invalidation required; load failure blocks startup |
| Token form | Opaque and self-contained both configurable | Frontend never assumes local decoding; server returns a unified permission set |
| Single-instance line | Shared baseline plus site configuration directories | Site variation stays in deployment config; cross-site fixes must be published per site |
| Approval implementation | Lightweight document flow instead of a workflow engine | Complex flows need separate evaluation; current linear approvals yield higher net benefit |

### 5. Boundaries of applicability

This scheme fits mid-to-large B2B SaaS with multiple tenants, roles, and business subjects, where functional boundaries must be configured by industry and customer, provided the team is willing to invest continuously in catalog governance, guard maintenance, and explicit registration. For single-tenant or lightweight tools, modularity and catalogs add unnecessary complexity and can be trimmed to a simpler shape; for customers requiring strong isolation, heavy customization, or independent data lifecycles, the shared single-instance delivery line is the more direct option without forcing them into shared instances. Shared tables do not suit every tenant either: when a few tenants' resource needs or compliance requirements diverge sharply from the mean, routing them to dedicated databases through a tenant directory or a hybrid model is the safer direction.

## Conclusion

The most useful judgment from this path is: **what makes a system SaaS rather than a deployed monolith is not how many processes it is split into, but at which layer customer variation is decided.** Deployment-time customization kept early delivery light but left branch proliferation, release overhead, and role inflation for later. Moving that variation to runtime turned tenant context, capability codes, data scopes, and database catalogs into one evaluable criterion; read/write gates and integration probes turned isolation from a convention into a mechanism; static guards and contract checks turned agreements into build failures. The cost is three kinds of continuing work, and the return is that onboarding no longer depends on releases, list and detail semantics agree, frontend and backend evaluate from one source, and all of those properties can be regression-verified.

## Further Reading

- [The Read Gate of Multi-Tenant Isolation: Persistence Lifecycle Callbacks and Aspect Ordering](/en/post/tenant-isolation-read-gate/)
- [Access Control Architecture for Multi-Tenant SaaS: Subject Capability Codes, Data Scopes, and Catalog-Driven Configuration](/en/post/multi-tenant-access-architecture/)

## References

1. Microsoft Learn · Multi-tenant and Azure SQL Database (shared database, tenant identifier, request context propagation, and row-level security). https://learn.microsoft.com/zh-cn/Azure/Architecture/guide/multitenant/service/sql-database
2. Spring Framework Reference · Advice Ordering (`@Order` controlling advice ordering on the same join point). https://docs.spring.io/spring-framework/reference/core/aop/ataspectj/advice.html
3. Hibernate ORM 6.6 User Guide (`@Filter` definition, parameterized filter conditions, and application to entity queries). https://docs.jboss.org/hibernate/orm/6.6/userguide/html_single/Hibernate_User_Guide.html
4. OWASP API Security Top 10 2023 · API1:2023 Broken Object Level Authorization (risk of accessing others' data via object identifiers). https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/
5. Jakarta Persistence 3.1 Specification (trigger timing of `@PrePersist` / `@PreUpdate` / `@PostLoad` lifecycle callbacks). https://jakarta.ee/specifications/persistence/3.1/jakarta-persistence-spec-3.1.html
6. RFC 7662 · OAuth 2.0 Token Introspection (querying token status and metadata for opaque tokens). https://www.rfc-editor.org/rfc/rfc7662
7. NIST SP 800-162 · Guide to Attribute Based Access Control (ABAC) Definition and Considerations (authorization over subject, object, action, and environment attributes). https://csrc.nist.gov/pubs/sp/800/162/upd2/final
8. OWASP API Security Top 10 2023 · API5:2023 Broken Function Level Authorization (deny by default and a consistent, easy-to-analyze authorization module). https://owasp.org/API-Security/editions/2023/en/0xa5-broken-function-level-authorization/
