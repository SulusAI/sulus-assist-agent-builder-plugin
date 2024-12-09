![Sulus Assist Agent Builder logo](assets/logo.png)

# Sulus Assist Agent Builder

This plugin is for Sulus Assist account owners who want one dedicated agent to design, build, test, and tune the other agents in a Space. It adds skills and setup steps so **Assist Agent Builder** can work with your fleet safely, with drafts and approvals before consequential changes.

## Install

1. In Sulus Assist, install this plugin from Integrations (From GitHub: `https://github.com/SulusAI/sulus-assist-agent-builder-plugin`, then add its skills to your Space).
2. Tell **Chief** in chat: **Set up Assist Agent Builder**, then turn on every setting Chief lists for the new builder agent.
3. Open a direct chat with **Assist Agent Builder** and say **start setup**.

## What it will and won't do

The builder drafts plans and proposed instruction text, asks before it changes another agent, and uses approval cards for instruction, model, schedule, and group changes when Assist shows them. It does not send mail, spend money, or purchase on its own unless you clearly ask in chat, and it cannot connect apps or change approval rules for other agents. Those steps stay with you in Settings.

## Updates

Plugins do not auto-update. When a new version is published, install it again or re-approve the plugin in your Space. See [CHANGELOG.md](CHANGELOG.md) for version history.

## What's included

Thirteen skills ship with this plugin:

- **assist-agent-builder**: Core behavior for the Assist Agent Builder agent: scope, safe defaults, and how it works with the fleet.
- **assist-agent-builder-onboarding**: Steps for Chief and first-run setup when the owner says start setup.
- **assist-agent-create**: How to interview, plan, and create a new agent with safe defaults.
- **assist-agent-eval**: Test scripts and pass or fail checks before handoff.
- **assist-agent-health-check**: Read-only review of other agents in the Space and reporting findings.
- **assist-builder-playbook**: Design rules, security checks, test shape, and how to talk to the owner.
- **assist-email-drafting**: Draft-only email help; sending only when the owner asks in chat.
- **assist-fleet-edit**: Changing another agent's instructions or adding one clock routine with owner approval.
- **assist-meeting-prep**: Short calendar briefings with read-only event access.
- **assist-option-cards**: When to use tappable choice cards versus plain questions.
- **assist-skill-authoring**: Creating, updating, or retiring Space skills other agents follow.
- **assist-standalone-routines**: Writing scheduled routines and what each run can see.
- **assist-system-reference**: Verified limits for tools, approvals, routines, memory, and skills (for the builder only).

## Support

Email [info@sulus.ai](mailto:info@sulus.ai).

## Legal

This plugin is licensed as described in [LICENSE](LICENSE). Terms: [https://sulus.ai/terms-and-conditions/](https://sulus.ai/terms-and-conditions/). Privacy: [https://sulus.ai/privacy-policy/](https://sulus.ai/privacy-policy/).

[Open Sulus Assist](https://assist.sulus.ai?utm_source=github&utm_medium=readme&utm_campaign=assist-agent-builder-plugin)
