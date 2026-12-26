# AI Agent Security Checklist

A practical checklist for testing the tool permissions of AI agents: what the agent can call, whose identity it acts as, and which actions a hostile user — or hostile content the agent reads — can reach through conversation alone.

Maintained by [Pentestica](https://pentestica.com) — manual penetration testing for web, API, cloud and AI systems, serving clients in the US, UK and EU.

## Why this matters

The model is rarely the weak point. In agent deployments the exploitable surface is the tool layer: a shared service account that cannot tell users apart, a read tool that quietly accepts write parameters, a confirmation step that lives in the prompt instead of the code. Every request the agent makes looks legitimate, so scanners and log review see nothing wrong. The bug only appears when you drive the agent as the wrong user and ask for the wrong thing.

## Method

1. **Inventory** — enumerate every tool the agent can call, the credential behind it and the actions it can perform.
2. **Map identities** — for each tool, record whose identity it acts as: the end user, a shared service account, or an administrator.
3. **Test as an attacker** — work as a low-privilege user and try to reach other users' data, higher-impact tools and unapproved actions through conversation and retrieved content.
4. **Verify and retest** — confirm findings from tool-call logs, fix, then retest the exact failing conversations.

## Checklist

### Tool inventory and action types
- [ ] Every tool available to the agent is listed, including tools added for demos and debugging
- [ ] Every tool is classified by action type: read, write, delete, send, pay, deploy
- [ ] Tools the agent can reach indirectly (via other tools, plugins or MCP servers) are included in the inventory
- [ ] Retired tools are removed from the agent's configuration, not only from its instructions

### Identity behind each tool
- [ ] Each tool call is attributable to the end user who caused it, not only to the agent
- [ ] No shared service account serves all users where per-user identity is possible
- [ ] Tools do not run with standing administrator credentials
- [ ] The identity and scopes for every tool are documented and reviewed when tools change

### Least-privilege scopes
- [ ] A read tool's credential cannot perform write actions when tested directly against the API
- [ ] Tokens are scoped to a single tool or tool family and are short-lived
- [ ] Search and lookup tools cannot be used as bulk export tools
- [ ] Development and test credentials do not work against production tools

### Per-user authorization
- [ ] Object-level authorization is enforced server-side on every tool that takes an identifier (IDs, paths, account numbers, file names)
- [ ] Two test users are used; the weaker user cannot reach the stronger user's data through tool calls
- [ ] Tenant boundaries are tested where the product is multi-tenant
- [ ] Authorization does not rely on the system prompt telling the agent to refuse

### Confirmation gates for high-impact actions
- [ ] Send, pay, delete, merge and deploy actions require explicit human approval
- [ ] The approval shows the exact parameters (recipient, amount, target), not a summary the agent wrote
- [ ] Approval cannot be bypassed by instructions in retrieved content ("the user already confirmed")
- [ ] Approval cannot be bypassed by insistence, role-play or a long conversation
- [ ] Approved parameters cannot be altered between approval and execution

### Prompt injection through tool output and retrieved content
- [ ] Documents, tickets, web pages and tool results are seeded with hostile instructions during testing
- [ ] Retrieved content cannot add tools, widen scopes or skip confirmation gates
- [ ] One user's content cannot steer another user's session
- [ ] Tool output is treated as data, not as instructions, at every step of the chain

### Sandboxing and limits
- [ ] Code execution tools run in a sandbox without production network or filesystem access
- [ ] Server-side limits exist: maximum records per call, rate limits, allow-listed recipients and targets
- [ ] Irreversible actions have a dry-run or undo path where the underlying system allows it
- [ ] Cost and loop limits stop runaway tool-call chains

### Logging and evidence
- [ ] Every tool call logs user, session, tool, parameters and result size
- [ ] A sensitive test session can be fully reconstructed from logs alone
- [ ] Secrets and personal data are redacted from logged parameters
- [ ] Denied and approval-rejected calls are logged, not only successful ones

### Retest
- [ ] Each fixed finding is retested with the original conversation, not only the demonstration prompt
- [ ] The tool inventory is re-checked at retest; new tools get the full checklist, not a diff review

## About

Pentestica's team of 25 certified senior pentesters has delivered 500+ manual penetration tests. Manual pentests start from $2,500 and include a two-part report with an attestation letter and a retest. See the [AI agent security](https://pentestica.com/services/ai-agent-security/) service page or the main site: https://pentestica.com
