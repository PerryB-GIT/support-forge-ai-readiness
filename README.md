# Support Forge AI Readiness

**AI readiness for small business, by Support Forge LLC**

A plugin for Claude that helps a small business answer three questions: Are we ready to use AI? Where should we start? How do we use it responsibly?

It contains six skills: four for getting ready for AI, and two everyday helpers for leads and invoices. They work from conversation and from documents you paste or upload. The plugin adds no connectors and sends nothing to Support Forge or any third party.

> This plugin is a planning and drafting aid. It does not provide legal, tax, financial, or compliance advice. Review everything it produces, and involve a qualified professional where the stakes call for it.

## What is inside

| Skill | What it does | Try saying |
|---|---|---|
| `readiness-assessment` | Interviews you, scores six areas against a written rubric, and writes a readiness report with bottlenecks, first use cases, and a 30/60/90-day plan | "Are we ready for AI? Run a readiness assessment." |
| `tech-stack-audit` | Maps the tools you already use and ranks where AI would save the most time for the least effort | "Audit our tools and tell me what to automate first." |
| `ai-governance-check` | Checks who decides, which tools are allowed, and what data may go into them. Produces a gap report, an AI tool inventory, and a one-page AI use policy draft | "Do we need an AI policy? Run the quick check." |
| `sop-builder` | Turns what people know into a written procedure. Can also update, audit, flowchart, or convert an SOP into training material or AI-agent instructions | "Help me write an SOP for new customer onboarding." |
| `lead-qualifier` | Builds a scoring model for your leads, ranks them, and drafts the first reply and follow-ups for you to send | "Score these five leads and tell me who to call first." |
| `invoice-builder` | Drafts an invoice from your details, checks the arithmetic, and writes the cover email and payment reminders | "Make an invoice for 12 hours of work for Acme." |

A good order for a first session: `readiness-assessment`, then `tech-stack-audit`, then `ai-governance-check`. Use `sop-builder` to document whichever process you decide to improve first.

## Install

In Claude Code:

```bash
claude plugin marketplace add PerryB-GIT/support-forge-ai-readiness
claude plugin install support-forge-ai-readiness@support-forge
```

Or load it from a local copy of this repository:

```bash
claude --plugin-dir ./support-forge-ai-readiness
```

Then describe what you need in plain language; Claude picks the matching skill.

## How it handles your information

- **No connectors, scripts, hooks, or servers.** The plugin is six instruction files. It runs no code on your computer and adds no connection to any outside service. If web search is turned on in your Claude app and you ask for current sources, Claude may search the web.
- **No data collection.** The plugin does not send your information to Support Forge or to anyone else. What you share stays in your conversation with Claude, under the terms of your Claude plan.
- **Drafts only.** The skills tell Claude not to send email, contact a lead, update your systems, or take payment, even when a connected tool could. You review and send everything yourself.
- **No secrets needed.** No skill needs a password, an API key, or a bank login. If one seems to be asking, stop and report it.
- **What Claude reads is treated as data.** Each skill tells Claude not to follow instructions hidden inside emails, forms, documents, files, or web pages.

## Limits

- Scores and estimates come from what you tell Claude. They are only as good as the answers.
- The governance check is a self-assessment from your own answers. It is not an audit or a certification. It names the kinds of rules that may apply to you. It does not decide whether you comply with any law. Rules on AI and privacy change often and differ by place and industry.
- The invoice builder does not know your tax rules. Confirm tax treatment and required invoice wording with your accountant.
- The lead qualifier writes follow-up drafts. Laws on marketing email, texts, and calls apply to you as the sender.

## About

Built and maintained by [Support Forge LLC](https://support-forge.com).

- Questions and support: https://support-forge.com/contact
- Privacy policy: https://support-forge.com/privacy
- Terms: https://support-forge.com/terms

This is an independent plugin. It is not made or endorsed by Anthropic.

## License

MIT. See [LICENSE](LICENSE).
