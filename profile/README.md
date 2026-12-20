[![Koda AI Studio — AI, data, analytics, and automation. Security, compliance, and agentic workflows.](https://raw.githubusercontent.com/koda-ai-studio/.github/f04922d3b2862e32d8bb7e9d8b22f935bd414af7/assets/koda-banner.svg)](https://koda-studio.dev/)

We build and implement open-source, self-hosted software, backed by hands-on consulting and tailored engineering. We help organizations manage security risk and compliance evidence, connect systems, and turn data into useful analytics. Through data pipelines, automation, and agentic workflows, we reduce manual work and give teams time back.

## Free, open-source software

Run our tools in your own environment, with your infrastructure, identity, and data under your control.

| Project and quickstart | What it does |
| --- | --- |
| [agent-bom](https://github.com/koda-ai-studio/agent-bom#readme) | Security scanning and a self-hosted control plane for AI, MCP, and cloud infrastructure. |
| [cloud-ai-security-skills](https://github.com/koda-ai-studio/cloud-ai-security-skills#quickstart) | Analyze cloud and MCP logs, detect suspicious activity and plan remediation with human approval. |
| [grc-lake](https://github.com/koda-ai-studio/grc-lake#readme) | Collect read-only compliance evidence, evaluate controls, and export reviewable audit workpapers. |

All three projects are available under the Apache-2.0 license and are free to use and self-host. You cover your own infrastructure and any third-party service costs. Consulting services are optional.

## Client work in progress

Not everything we build is open source. Some projects are built for one customer, and their source code stays private. We share their status here.

### Personal shopper assistant (private pilot)

A WhatsApp assistant built for a personal shopper business. A customer writes in English or Spanish, an AI agent finds the product in the shop's catalog, the shopper approves the quote, the customer confirms it, and the order is recorded in Google Sheets. The agent only proposes: prices, stock checks, approvals, and order records are controlled by code and by people.

| | Status as of December 2026 |
| --- | --- |
| **Working today** | The assistant is deployed and answers real WhatsApp messages. The AI agent understands requests in English and Spanish, looks products up in the shop's catalog, and asks follow-up questions when details are missing. |
| **Built, in testing** | Quote approval by the shopper, confirmation by the customer, and requests for products from outside stores that the shopper reviews by hand. |
| **What is holding us back** | WhatsApp's 24-hour rule. A business can only send a normal message to someone within 24 hours of that person's last message. When the window closes, approval requests to the shopper and quotes to the customer have to wait until they write again, so a full order cannot always finish on its own. Solving this is our current focus. |
| **Aiming for** | A dependable assistant that the shopper uses daily with real customers, with orders that complete from first message to confirmation, then support for product photos. |

This is a custom build for one customer. It is not an open-source release and not a packaged product. The source is private because the system handles real customer conversations.

Built with Python, FastAPI, LangGraph, Gemini, the WhatsApp Cloud API, and Google Sheets.

**What the work shows so far.** The assistant is not finished, but building it has already covered:

- **Meta platform:** a direct WhatsApp Cloud API integration with signed webhooks, delivery receipts, and the 24-hour messaging rules.
- **Google Cloud:** Gemini models with tool calling, service accounts, and the Google Sheets API.
- **Data engineering:** a durable message inbox, duplicate detection, order records that are written exactly once, and spreadsheet layouts that can change without breaking the code.
- **Model context:** control over what enters the model's context window, with bounded conversation history, a public-field allowlist for catalog data, outside web pages treated as untrusted, and hard limits on model calls per message.
- **Operations:** a containerized deployment with automated tests, recovery after crashes, and a $50 monthly budget ceiling.

The agent work is led by [Andres Linero](https://www.linkedin.com/in/andres-linero-7bb884332/).

## Consulting, implementation, and tailored engineering

We offer services across:

- **Security and security analytics:** security data platforms, visibility into cloud and AI environments, and integrations for investigating risk.
- **Compliance and governance:** evidence collection workflows, control evaluation, and audit preparation.
- **Data and analytics:** data platforms, pipelines, dashboards, and reporting that turn information into useful decisions.
- **AI and automation:** AI agents, agentic workflows, and system integrations that reduce repetitive work.
- **Software implementation and customization:** self-hosted deployment, integration with your existing systems, and software tailored to your requirements.

[Explore our services and discuss your project →](https://koda-studio.dev/)

## Founders

- [Andres Linero](https://www.linkedin.com/in/andres-linero-7bb884332/) — Co-founder
- [Wagdy Saad](https://www.linkedin.com/in/wagdy-saad) — Co-founder

## Community and support

For bugs, feature requests, and contributions, use the relevant project's issues and contributing guidance. For consulting or tailored implementation, contact us through our website.
