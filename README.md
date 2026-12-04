### Mark Lerner

Applied AI engineer and co-founder of RebarHQ. I build agent systems for revenue teams and deploy them with the people who use them.

Before engineering I spent twelve years running go-to-market systems (Marketo, Salesforce, HubSpot, reverse ETL). That is why most of what is here is about one thing: making an agent's output something a business can check.

#### Open source

Eleven libraries extracted from a production agent platform, published December 2026. MIT-licensed, typed, tested on Python 3.11 to 3.14, each with a 15-second demo.

**Evidence and decisions**

- [decision-spec](https://github.com/MarkLernReBar/decision-spec): write a rubric in YAML; every judgment cites stored evidence or abstains
- [evidence-web](https://github.com/MarkLernReBar/evidence-web): web reading that tells "the page said no" apart from "I never read the page"
- [mail-oracle](https://github.com/MarkLernReBar/mail-oracle): works out a company's email pattern from DNS and known addresses, and says so when it cannot
- [measured-osint-skills](https://github.com/MarkLernReBar/measured-osint-skills): research skills for agents, each published with its measured result

**Agent safety and plumbing**

- [mcp-grant-proxy](https://github.com/MarkLernReBar/mcp-grant-proxy): an MCP proxy that holds the tenant's secret so the agent never does
- [agui-replay-ledger](https://github.com/MarkLernReBar/agui-replay-ledger): resume an agent's UI stream after a dropped connection; signed cursors, tamper-evident ledger
- [django-tenant-outbox](https://github.com/MarkLernReBar/django-tenant-outbox): side effects that happen once per tenant, even when a worker crashes

**Evaluation and engineering discipline**

- [agent-behavior-eval](https://github.com/MarkLernReBar/agent-behavior-eval): did the change really help? Paired A/B runs with negative controls
- [arch-check](https://github.com/MarkLernReBar/arch-check): keeps a large codebase inside its boundaries
- [survive-cap](https://github.com/MarkLernReBar/survive-cap): capacity forecasting with survival curves
- [bb-change-gate](https://github.com/MarkLernReBar/bb-change-gate): skips a scheduled agent run when nothing has changed

**Applications**

- [deepfleet](https://github.com/MarkLernReBar/deepfleet): run and observe fleets of LangChain deep agents
- [antigravity-plugin-hillclimb](https://github.com/MarkLernReBar/antigravity-plugin-hillclimb): test whether an agent change improves cases it has not seen

#### Contact

[LinkedIn](https://www.linkedin.com/in/markzlerner)
