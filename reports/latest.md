<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/quequegerones/n8n-enterprise-demand-digest/main/assets/n8n-logo-white-accent.png"><img src="https://raw.githubusercontent.com/quequegerones/n8n-enterprise-demand-digest/main/assets/n8n-logo-black-accent.png" alt="n8n" height="28"></picture>

# Enterprise demand digest, week of 2026-11-23

*Independent analysis of n8n's public feature-request forum. Not affiliated with n8n.*

89 feature requests from the [n8n community forum](https://community.n8n.io/c/feature-requests/5), classified with Jev (TypeSafe) and ranked by forum demand × estimated enterprise impact. These are public signals of possible enterprise needs, not account data.

## Where possible enterprise needs concentrate

| # | Area | Priority | Requests | Votes | Top request |
|---|---|---|---|---|---|
| 1 | **integrations nodes** | 32.1 | 62 | 1806 | [Support for Stream in HTTP Request node and OpenAI node](https://community.n8n.io/t/support-for-stream-in-http-request-node-and-openai-node/23771) |
| 2 | **observability reliability** | 11.6 | 4 | 523 | [Capturing n8n flows with Observability & Evaluations platforms like Langfuse, Comet Opik, etc](https://community.n8n.io/t/capturing-n8n-flows-with-observability-evaluations-platforms-like-langfuse-comet-opik-etc/75764) |
| 3 | **credentials secrets** | 10.6 | 4 | 475 | [Select credentials via expression](https://community.n8n.io/t/select-credentials-via-expression/5150) |
| 4 | **ai agents** | 5.4 | 7 | 149 | [Enable Reasoning Parameters Across All Compatible Models in AI Agent Node](https://community.n8n.io/t/enable-reasoning-parameters-across-all-compatible-models-in-ai-agent-node/164505) |
| 5 | **environments devops** | 4.9 | 4 | 86 | [Option for blocking parallel workflow execution](https://community.n8n.io/t/option-for-blocking-parallel-workflow-execution/2842) |
| 6 | **editor experience** | 2.6 | 4 | 125 | [How to set default “Error Workflow” for new workflows](https://community.n8n.io/t/how-to-set-default-error-workflow-for-new-workflows/7598) |

## Top 10 roadmap candidates

| Request | Area | Impact (0 to 3) | Votes | Priority |
|---|---|---|---|---|
| [Capturing n8n flows with Observability & Evaluations platforms like Langfuse, Comet Opik, etc](https://community.n8n.io/t/capturing-n8n-flows-with-observability-evaluations-platforms-like-langfuse-comet-opik-etc/75764) | observability reliability | 2.16 | 254 | 3.6 |
| [Select credentials via expression](https://community.n8n.io/t/select-credentials-via-expression/5150) | credentials secrets | 2.02 | 309 | 3.3 |
| [Retrieve LLM Token Usage in AI Agents](https://community.n8n.io/t/retrieve-llm-token-usage-in-ai-agents/68714) | observability reliability | 2.02 | 143 | 3.14 |
| [Automatic Retry of Workflows](https://community.n8n.io/t/automatic-retry-of-workflows/5310) | observability reliability | 2.08 | 79 | 3.04 |
| [Access saved credentials from "expressions"](https://community.n8n.io/t/access-saved-credentials-from-expressions/857) | credentials secrets | 2.34 | 89 | 2.89 |
| [Support for Stream in HTTP Request node and OpenAI node](https://community.n8n.io/t/support-for-stream-in-http-request-node-and-openai-node/23771) | integrations nodes | 1.81 | 179 | 2.55 |
| [Dynamically select credentials in nodes](https://community.n8n.io/t/dynamically-select-credentials-in-nodes/68113) | credentials secrets | 2.21 | 29 | 2.35 |
| [Feature Request: Custom Nodes for Microsoft Office (Word, Excel, PowerPoint, Access, OneNote, etc.)](https://community.n8n.io/t/feature-request-custom-nodes-for-microsoft-office-word-excel-powerpoint-access-onenote-etc/78210) | integrations nodes | 2.03 | 31 | 2.24 |
| [Option for blocking parallel workflow execution](https://community.n8n.io/t/option-for-blocking-parallel-workflow-execution/2842) | environments devops | 2.08 | 41 | 2.23 |
| [Add concurrency in workflow settings](https://community.n8n.io/t/add-concurrency-in-workflow-settings/44103) | environments devops | 2.01 | 44 | 2.21 |

## Partner or community node first?

Requests that look tied to one setup or a niche tool. A partner, a template or a community node may cover them, but commercial context and effort are missing: treat this as a question, not a no.

- [Agents: setting the OpenAI service tier (Flex) in the agent config and the advanced panel](https://community.n8n.io/t/agents-setting-the-openai-service-tier-flex-in-the-agent-config-and-the-advanced-panel/328474) (0 votes)
- [Support Jotform Enterprise API domain (subdomain.jotform.com/API) in the JotForm node](https://community.n8n.io/t/support-jotform-enterprise-api-domain-subdomain-jotform-com-api-in-the-jotform-node/328901) (0 votes)

## Needs a human look

- [Add concurrency in workflow settings](https://community.n8n.io/t/add-concurrency-in-workflow-settings/44103): area unclear: human review
- [Pass query parameter to hosted Chat Trigger as metadata](https://community.n8n.io/t/pass-query-parameter-to-hosted-chat-trigger-as-metadata/51846): area unclear: human review
- [How to set default “Error Workflow” for new workflows](https://community.n8n.io/t/how-to-set-default-error-workflow-for-new-workflows/7598): area unclear: human review
- [Audit event for stopped executions (who stopped it), including waiting executions](https://community.n8n.io/t/audit-event-for-stopped-executions-who-stopped-it-including-waiting-executions/330232): high impact, little demand yet: validate with customers
- [Approval is not execution: a decision-routing issue fixed in an n8n community node](https://community.n8n.io/t/approval-is-not-execution-a-decision-routing-issue-fixed-in-an-n8n-community-node/329222): area unclear: human review
- [Overview: Time Saved for subworkflows](https://community.n8n.io/t/overview-time-saved-for-subworkflows/132687): area unclear: human review

## Low forum signal: identity access and governance compliance

Almost no forum demand for identity access and governance compliance. Two readings: much of it already ships (SSO and LDAP, environments and Git version control on Business; audit logging, log streaming and external secret stores on Enterprise, per [n8n.io/pricing](https://n8n.io/pricing/)), and buyers who need more raise it in sales calls and support tickets rather than on a public forum. To tell them apart, the next input for this workflow would be CRM deal notes and support tickets, weighted by account size.

---

*Method: votes and replies from community.n8n.io. Jev answers three typed questions per request: product area (choice), enterprise impact (score 0 to 3) and one-off probability (yes/no). Priority = log2(1 + votes + replies/2) × max(0, impact − 1)/2 × (1 − 0.7 × one-off). Weights live in code and can change without re-running the model.*