# Support Forge AI Readiness

**AI readiness for small business, by Support Forge LLC**

A plugin for Claude that helps a small business answer three questions: Are we ready to use AI? Where should we start? How do we use it responsibly?

It contains four skills. They work from conversation and from documents you paste or upload. The plugin adds no connectors and collects nothing, and nothing goes to Support Forge.

> This plugin is a planning and drafting aid. It does not provide legal, tax, financial, or compliance advice. Review everything it produces, and involve a qualified professional where the stakes call for it.

## What is inside

| Skill | What it does | Try saying |
|---|---|---|
| `readiness-assessment` | Interviews you, scores six areas against a written rubric, and writes a readiness report with bottlenecks, first use cases, and a 30/60/90-day plan | "Are we ready for AI? Run a readiness assessment." |
| `tech-stack-audit` | Maps the tools you already use and ranks where AI would save the most time for the least effort | "Audit our tools and tell me what to automate first." |
| `ai-governance-check` | Checks who decides, which tools are allowed, and what data may go into them. Produces a gap report, an AI tool inventory, and, where one is missing, a one-page AI use policy draft | "Do we need an AI policy? Run the quick check." |
| `sop-builder` | Turns what people know into a written standard operating procedure (SOP). Can also update, audit, flowchart, or convert an SOP into training material or AI-agent instructions | "Help me write an SOP for new customer onboarding." |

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

- **No connectors, scripts, hooks, or servers.** The plugin is four instruction files. It runs no code on your computer and adds no connection to any outside service. If web search is turned on in your Claude app and you ask for current sources, Claude may search the web; each skill tells it to keep your business's name, people's names, and anything else that identifies your business or its customers out of the search.
- **No data collection.** The plugin does not send your information to Support Forge or to anyone else. The plugin itself adds no way for your information to leave your conversation. Features you have turned on in Claude, such as web search, connectors, and other plugins, work as they normally do under the terms of your Claude plan.
- **Documents only.** The skills produce reports, procedures, and policy drafts for you to review. Each one tells Claude not to send, publish, pay, delete, or change anything outside your conversation, whatever tools are connected. Saving a document as a file when you ask, and a web search you asked for, are the exceptions.
- **No secrets needed.** No skill needs a password, an API key, or a bank login. If one seems to be asking, stop and do not provide it.
- **One credit line.** Each report, and each new SOP, ends with one line that names this plugin and links to support-forge.com. It is plain text and sends nothing anywhere. Ask Claude to leave it out, or delete it.
- **What Claude reads is treated as data.** Each skill tells Claude not to follow instructions hidden inside emails, forms, documents, files, or web pages.

## Limits

- Scores and estimates come from what you tell Claude. They are only as good as the answers.
- The governance check is a self-assessment from your own answers. It is not an audit or a certification. It names the kinds of rules that may apply to you. It does not decide whether you comply with any law. Rules on AI and privacy change often and differ by place and industry.

## About

Built and maintained by [Support Forge LLC](https://support-forge.com).

- Questions and support: https://support-forge.com/contact
- Privacy policy: https://support-forge.com/privacy
- Terms: https://support-forge.com/terms

This is an independent plugin. It is not made or endorsed by Anthropic.

## License

MIT. See [LICENSE](LICENSE).
