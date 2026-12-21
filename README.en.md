<div align="center">

# AI Integrator

**A Claude Code and Codex plugin that builds a customer-facing AI agent for your business in about 10 minutes.**
Describe your business in plain words: it plans the agent, builds it, tests it against 60+ scenarios and helps you connect it to your channels. Free and open.

<img src="docs/demo.gif" width="300" alt="AI Integrator builds an agent: one phrase, a plan, the build, the checks">

[Get started](#get-started) · [What it does](#what-it-does) · [Cost](#cost) · [Русский](README.md)

If the plugin helped you, please give it a ⭐ so others can find it.

</div>

## Who it is for

- **Business owners and staff without a developer:** clinics, beauty salons, car services, schools, real estate, shops.
- **Integrators** who build agents for clients and want less manual work.

The agent answers customers in WhatsApp, Telegram, Instagram, Avito and on your website, takes requests and hands the conversation to a human when needed. It runs on the [Suvvy](https://suvvy.ai) AI-agent platform; customer data is stored in Russia.

## Get started

Send this to your coding agent:

> Read AGENTS.md in https://github.com/dimakaig/ai-integrator, install everything yourself and help me create an AI agent for my business.

Or install it as a plugin. In Claude Code:

```
/plugin marketplace add dimakaig/ai-integrator
/plugin install ai-integrator@ai-integrator
```

In Codex:

```
codex plugin marketplace add dimakaig/ai-integrator
codex plugin add ai-integrator@ai-integrator
codex mcp login suvvy
```

Then say: "Run the AI Integrator".

From there it leads the way. Your part: create a Suvvy account, click "Allow" and describe your business in your own words. It does the setup.

## What it does

- **Builds the agent** from your website and your description: instructions, knowledge base, requests to staff, follow-ups
- **Tests it** on 50 general scenarios plus 10+ for your niche: made-up prices and discounts, wrong answers, jailbreak attempts, complaints, a customer in distress, reaching the goal
- **Fixes what failed** and re-runs the checks, then reports what passed and what did not
- **Audits a live agent:** where it loses customers and why
- **Sends regular reports** on a schedule

Ready-made niche scenarios: [beauty salons](examples/salon.md), [clinics](examples/clinic.md), [car services](examples/autoservice.md), [schools](examples/school.md), [real estate](examples/realty.md). For other businesses it adapts the closest one.

## Cost

The plugin is free. You pay for the agent's replies and test runs (from your Suvvy balance) and for your coding agent's own plan. Before running checks the plugin tells you the approximate cost.

## What it does not do

- It does not log into your accounts for you: passwords, codes and the "yes" on important steps stay with you
- It does not guarantee error-free answers: checks lower the risk but do not remove it

## Language

The skill is written in Russian and its niche presets target the Russian-speaking market. Using it in other languages has not been tested yet.

## License

[MIT](LICENSE)
