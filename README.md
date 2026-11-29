# Assembler

**Hackathon prototype · September 2026 · Not production-ready**

Assembler is an independent hackathon submission built around AssemblyAI voice agents. The source was shared for hackathon review, not as a maintained open-source product. No open-source license is offered for the original project code; third-party components remain subject to their applicable licenses.

## Problem

A business voice agent needs more than a prompt: it needs structured data, approved actions, integrations, decision rules and escalation paths. Configuring these separately makes real workflows harder to review and verify.

## Approach

Assembler turns a described business workflow into a reviewable Agent Blueprint using curated, deterministic workflow configuration, rather than LLM-generated blueprints. The operator reviews the fields, tool contracts, connections and rules before creating an AssemblyAI voice agent.

`Business intent → validated Blueprint → bounded tools and rules → AssemblyAI voice → recorded outcome`

The prototype includes record capture, escalation, booking, optional Calendar and Sheets integrations, and a studio for reviewing calls, tool activity and outcomes.

## Outcome and evidence

- The September 30, 2026 verification record reports 53/53 automated tests, a TypeScript check and a successful build. External-provider tests use mocks where applicable.
- A recorded Auto Repair voice run demonstrates emergency escalation and post-tool conversation continuation.
- A separate Harbor Table restaurant workflow demonstrates integration behavior; it is not a second recorded live voice run.
- These are historical hackathon results, not a fresh verification or a claim of customer adoption.

## Scope and limitations

Assembler was built for a single operator. It does not provide account authorization or tenant isolation, and is not suitable for public multi-user production use. SMS is simulated; broader live external-service coverage remains incomplete. Do not enter real customer data. No supported installation, deployment or ongoing maintenance is promised.

## Portfolio case study

[Assembler — recorded project film and engineering case study](https://shaheer-builds-portfolio.vercel.app/work/assembler.html)

Historical hackathon reviewer records: [reviewer evidence](REVIEWER_EVIDENCE.md) · [validation notes](docs/ASSEMBLER_VALIDATION.md).
