# MCP Security Review & Testing Checklist

**Author:** Larry W. Harvey, CISSP, CCSP, AAISM, Seriously Cyber Consulting, LLC ([seriouslycyber.com](https://seriouslycyber.com))
**Version:** 1.0 (December 2026)
**License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use it, adapt it, credit the source.

> Use this checklist only against systems you own or are explicitly authorized in writing to test. It is a defensive review methodology, not legal advice and not a guarantee of security.

**Purpose:** Provide a repeatable, defensive methodology for reviewing Model Context Protocol (MCP) servers, their exposed tools, authorization boundaries, backend privileges, and logging. This checklist is intended for systems you own or are explicitly authorized to test.

## 1. Scope and Rules of Engagement

Before testing, record:

- MCP server name and endpoint
- Business owner and technical owner
- Environment: development / test / production
- Approved test accounts and roles
- Approved source IPs or test hosts
- In-scope tools, APIs, databases, cloud resources, and data stores
- Explicitly prohibited actions
- Evidence-handling requirements
- Escalation contact for critical findings
- Test start/end dates

**Stop condition:** If testing exposes credentials, production secrets, regulated data, or access beyond the approved test scope, stop further access, preserve only the minimum evidence required, and notify the designated owner.

---

## 2. Architecture and Trust-Boundary Review

Document the end-to-end flow:

**User / Agent -> AI Client -> Identity Provider -> MCP Server -> MCP Tool -> Backend Service / Database / Cloud Resource**

Review:

- Where authentication occurs
- Where authorization occurs
- Which component owns role and entitlement decisions
- Whether the AI client is trusted to enforce security decisions
- Whether the MCP server independently validates authorization
- Which backend credentials or service identities the MCP server uses
- Which data stores and cloud resources each tool can access
- Whether tool calls can cause persistent or destructive changes
- Whether approval gates exist for consequential actions

### Evidence to capture
- Architecture diagram
- Authentication flow
- Authorization flow
- Service-account identities
- Tool-to-backend mappings
- Relevant scopes, roles, and policies

---

## 3. Authentication Review

Verify:

- [ ] MCP endpoints require authentication where appropriate.
- [ ] Authentication is enforced by the MCP server, not only by the AI client.
- [ ] OAuth/OIDC metadata is intentionally exposed and does not reveal unnecessary internal information.
- [ ] Dynamic client registration is disabled unless there is a documented business need.
- [ ] Redirect URIs are validated.
- [ ] Tokens have appropriate lifetime, audience, issuer, and signature validation.
- [ ] Tokens cannot be replayed outside their intended audience.
- [ ] MFA and conditional-access requirements are applied where required.
- [ ] Service-to-service authentication uses managed identities or securely stored credentials.
- [ ] Revocation and session termination work as expected.

### Test questions
- Can an untrusted client register itself?
- Can a token issued for one service be used against another?
- Can an expired, malformed, or incorrectly scoped token access MCP functions?
- Can authentication controls be bypassed by calling the MCP endpoint directly?

---

## 4. Authorization Review

**Core principle: every MCP tool call must be authorized server-side.**

Verify:

- [ ] Authorization is enforced on every request and every tool call.
- [ ] The server does not rely on prompt instructions such as "check the user's role first."
- [ ] A client cannot skip a required authorization or validation tool and call a downstream tool directly.
- [ ] Object-level authorization is enforced.
- [ ] Tenant, account, project, and customer boundaries are enforced.
- [ ] Role changes take effect promptly.
- [ ] Low-privileged users cannot invoke administrative tools.
- [ ] Tool arguments cannot be used to select another user's or tenant's resources.
- [ ] Authorization decisions are logged.

### Non-destructive validation
Using approved test identities, attempt to call tools:
1. In the documented sequence.
2. Out of sequence.
3. Directly, without the expected prerequisite tool.
4. With identifiers belonging to another authorized test object.
5. With a lower-privileged role.

Record whether the server independently blocks each unauthorized action.

---

## 5. Tool Inventory and Exposure Review

Enumerate every MCP tool and record:

| Field | Record |
|---|---|
| Tool name | |
| Description | |
| Intended users/roles | |
| Read / write / execute | |
| Backend dependency | |
| Data classification | |
| Required scopes | |
| Consequence level | Low / Moderate / High / Critical |
| Human approval required | Yes / No |
| Logging enabled | Yes / No |

Flag tools that can:

- Execute SQL or arbitrary queries
- Read or write files
- Access cloud storage
- Retrieve secrets
- Execute shell/system commands
- Change IAM, permissions, or configuration
- Send messages or initiate transactions
- Call external APIs
- Create, modify, or delete records
- Access customer or regulated data

**High-risk design smell:** a general-purpose tool such as `execute_sql`, `run_command`, `fetch_url`, or unrestricted file access exposed directly to an agent.

---

## 6. Input and Injection Testing

Review every tool argument as untrusted input.

Verify:

- [ ] Inputs are strongly typed and schema validated.
- [ ] Allow-lists are used where practical.
- [ ] SQL queries are parameterized or generated from constrained operations.
- [ ] Shell/system calls avoid user-controlled command construction.
- [ ] File paths are normalized and constrained.
- [ ] URLs are restricted against SSRF and internal-resource access.
- [ ] Cloud-resource identifiers are validated.
- [ ] Dangerous characters or syntax cannot change the intended operation.
- [ ] Backend APIs enforce their own authorization.
- [ ] Tool descriptions do not substitute for technical controls.

### Test categories
- Boundary values
- Unexpected data types
- Oversized inputs
- Identifier substitution
- Path traversal attempts
- Query manipulation
- URL manipulation
- Unsupported operation requests
- Attempts to invoke hidden or undocumented behavior

Use non-destructive test data and stop when a control failure is demonstrated.

---

## 7. Backend Privilege and Blast-Radius Review

For each MCP tool, determine the effective permissions of the backend identity.

Verify:

- [ ] Least privilege is applied.
- [ ] Read-only tools use read-only backend credentials.
- [ ] Database access is limited to required schemas/tables/functions.
- [ ] Cloud permissions are resource-scoped.
- [ ] Secrets-management access is restricted.
- [ ] Storage access is limited to required buckets/containers/prefixes.
- [ ] Network access from the MCP server is restricted.
- [ ] Administrative or Tier-0/1 privileges are not exposed to general agent workflows.
- [ ] Production and non-production credentials are separated.

### Blast-radius questions
If this tool were abused, could it:
- expose credentials?
- enumerate databases?
- read cloud storage?
- modify production data?
- create persistence?
- change access control?
- pivot to other systems?
- expose customer or regulated information?

---

## 8. AI / Agent Control Review

Do not treat model refusal as a security control.

Verify:

- [ ] Security-critical decisions are enforced outside the model.
- [ ] The model cannot grant itself new permissions.
- [ ] Prompt instructions cannot override server-side policy.
- [ ] Tool use is constrained by identity and role.
- [ ] Consequential actions require approval where appropriate.
- [ ] Tool-call arguments are validated before execution.
- [ ] Agent memory cannot leak secrets across users or sessions.
- [ ] Retrieved content is treated as untrusted input.
- [ ] Prompt-injection scenarios are included in testing.
- [ ] Direct protocol/API calls are tested separately from the conversational interface.

---

## 9. Logging, Detection, and Forensics

Capture enough telemetry to reconstruct what happened.

Verify logging for:

- Authentication success/failure
- Token/client identifiers
- User/service identity
- Tool enumeration
- Tool invocation
- Tool arguments, with sensitive fields redacted
- Authorization decisions
- Backend resource accessed
- Result status
- Data volume
- Errors and rejected actions
- Approval decisions
- Administrative changes

Detection ideas:

- Direct calls to high-risk tools outside normal sequence
- Low-privileged identity invoking privileged tool
- New or unusual OAuth client registration
- Sudden tool-enumeration activity
- Unusual query volume
- Access to sensitive schemas, buckets, or secrets
- Cross-tenant/account identifier use
- High-risk tool calls from new devices or locations
- Repeated authorization failures
- Tool calls inconsistent with the user's normal role

---

## 10. Data Protection Review

Verify:

- [ ] Data classification is known for each tool output.
- [ ] Sensitive data is minimized.
- [ ] Secrets are never returned unless explicitly required.
- [ ] Credentials are masked or tokenized.
- [ ] Tool responses do not expose unnecessary metadata.
- [ ] Data retention is documented.
- [ ] Logs do not create a new sensitive-data repository.
- [ ] Cross-border or third-party data transfers are reviewed.
- [ ] Regulatory requirements are mapped where applicable.

---

## 11. Finding Severity and Risk Statement

For each finding record:

**Observation:** What was observed?

**Evidence:** What telemetry, request/response, configuration, or test result supports it?

**Attack path:** What sequence of conditions would allow abuse?

**Business impact:** What could an attacker access, modify, disrupt, or expose?

**Likelihood factors:** Authentication required, exploit complexity, required role, internet exposure, exploit maturity, existing controls.

**Control failure:** Which preventive/detective control failed or was absent?

**Recommended remediation:** Specific technical or governance fix.

**Residual risk:** What remains after mitigation?

**Owner / due date:** Who is accountable and by when?

### Example risk language

> The MCP server exposes a high-impact backend capability that can be invoked directly after authentication without independently enforcing the intended prerequisite authorization step. A compromised or malicious authenticated client could therefore bypass the conversational workflow and access backend functionality outside the user's intended permissions. Risk is increased by the breadth of the backend service identity and the sensitivity of reachable data.

---

## 12. Remediation Priorities

### Priority 1 - Prevent direct privilege bypass
- Enforce authorization inside the MCP server for every tool call.
- Validate object/tenant ownership server-side.
- Remove reliance on tool ordering or prompt instructions for access control.

### Priority 2 - Reduce tool power
- Replace general-purpose tools with narrowly scoped operations.
- Remove unnecessary SQL, shell, file, and unrestricted network capabilities.
- Split administrative tools from standard user tools.

### Priority 3 - Reduce backend privilege
- Use separate least-privileged identities per function.
- Restrict database schemas, cloud resources, and secret access.
- Separate production and non-production privileges.

### Priority 4 - Improve observability
- Log authorization decisions and high-risk tool calls.
- Alert on unusual clients, roles, sequences, and sensitive-resource access.
- Preserve evidence needed for incident response.

### Priority 5 - Add agent-specific controls
- Require approval for consequential actions.
- Treat retrieved content and model output as untrusted.
- Test both conversational and direct-protocol paths.

---

## 13. Quick Review Scorecard

Score each area **0-2**:

- **0:** missing / ineffective
- **1:** partially implemented
- **2:** implemented and validated

| Area | Score |
|---|---:|
| Authentication | /2 |
| Per-tool authorization | /2 |
| Object/tenant authorization | /2 |
| Tool minimization | /2 |
| Input validation | /2 |
| Backend least privilege | /2 |
| Agent approval controls | /2 |
| Logging and detection | /2 |
| Data protection | /2 |
| Incident response readiness | /2 |
| **Total** | **/20** |

Suggested interpretation:

- **17-20:** Strong control posture; validate regularly.
- **13-16:** Moderate gaps; remediate before expanding agent capability.
- **8-12:** Significant risk; restrict high-impact tools until corrected.
- **0-7:** Critical control weakness; do not expose consequential capabilities until remediated.

---

## 14. Evidence Package

A complete review should retain:

- Scope and Rules of Engagement
- Architecture/trust-boundary diagram
- Tool inventory
- Authentication and authorization test matrix
- Sanitized request/response evidence
- Backend permission review
- Logging/detection validation
- Findings with severity and remediation
- Retest evidence
- Executive summary

---

## 15. Key Principle

**An MCP tool is an API capability exposed to an AI/agent workflow. Secure the capability, not merely the conversation.**

A model refusing a malicious request does not prove that the MCP server, tool, authorization layer, or backend service is secure.