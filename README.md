# agency ai client portal: per-client vs per-message pricing, what the AI handles alone, and which CloseBot plan fits (plan table + usage math)

Three billing models cover almost every agency AI client portal: a flat fee per client, a fee per seat, or a metered charge per message. The one you land on decides your margin more than any feature comparison. CloseBot bills per message, and its portal is built for agencies selling done-for-you AI agents into client CRMs, not for agencies that only want a tidier way to collect files.

Below are the plans and every metered cost CloseBot publishes, the arithmetic for weighing a per-client tool against a per-message one, and the charges that appear after you have paid.

> **Quick read.** CloseBot suits agencies that build lead-qualification and booking agents for clients, with native HubSpot and HighLevel integrations and a white-label portal each client logs into. The Free plan is $0 and includes 100 messages a month, which is enough to build one agent and put it in front of a client. Two things to settle before you pay: what your monthly message volume works out to at $0.012 per message on the Agency plan, and whether your clients want an account at all, because CloseBot's portal is a login.
>
> 👉 [Start on the free plan and build one agent](https://app.closebot.com/a?fpr=li87)

## CloseBot plans: what the four tiers are for

CloseBot splits its offering by who owns the client relationship rather than by feature count. Business is for a company running agents for itself. Agency is for a company reselling agents and keeping the margin, and the difference matters: the Business plan does not give you re-billing or white labeling, so an agency that starts there ends up changing plans anyway.

| Plan | Built for | Price | Billing | Get started |
| --- | --- | --- | --- | --- |
| **Free** | Testing the platform, or one small business with low lead volume | $0; 100 messages a month included, then $0.08 per message | Monthly, no commitment | [Start free](https://app.closebot.com/a?fpr=li87) |
| **Business** | A single business running its own agents | Monthly subscription; no per-message charge inside the plan limit; wallet-based overage protection past it. Subscription figure is listed on the plan page | Monthly, 7-day trial before the first charge | [Check the current Business price](https://app.closebot.com/a?fpr=li87) |
| **Agency** | Agencies selling done-for-you agents and re-billing them | Monthly subscription plus a flat $0.012 per message that you re-bill at your own markup. Subscription figure is listed on the plan page | Monthly, 7-day trial before the first charge | [Open the Agency plan](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |
| **Growth** | SLAs, compliance, quarterly audits, high volume | Custom quote | Custom | [Ask about Growth](https://app.closebot.com/a?fpr=li87) |

The Free plan carries one real limit beyond message volume: some of the more advanced job flow actions are not available on it. Build your first agent there to test the builder, then move up when a paying client is attached to it.

## What the plan price does not include

Message volume is the headline meter, not the only one. Every item below is charged separately or metered on top of the subscription.

| Metered item | Rate | Where it applies |
| --- | --- | --- |
| Messages past the free allowance | $0.08 per message | Free plan |
| Agency messages | $0.012 per message, re-billable at your markup | Agency plan |
| Business messages | No per-message charge within the plan limit; wallet-based overage protection beyond it | Business plan |
| Knowledge library storage | 1MB included, then $0.10 to $3.00 per MB per month depending on volume | All plans |
| AI provider tokens | Your own Anthropic or OpenAI API keys; CloseBot does not cover provider costs | All plans on V2 |

Two of these catch people. Storage is billed on text content only, so a 1MB allowance covers roughly 1,000 pages of text and video is charged on its transcript, which makes the included megabyte go further than it sounds. The API keys are the bigger line: on V2 you bring your own Anthropic or OpenAI key, so your true monthly cost is subscription plus messages plus whatever your model provider charges you. Run a pilot month before quoting a client a fixed price.

There are no refunds. The 7-day trial on any paid plan and the permanent free tier are the risk buffer, so use them rather than planning to reverse a charge.

## Per client, per seat, or per message: run the numbers

Dora publishes the clearest per-client number in this category: the first client is free forever, then $10 per client per month, charged when you add the client. Team seats are unlimited and the people on the client's side are not billed, so a client with five approvers costs the same as a client with one. Archived clients drop off at the next renewal. On that published rate, 10 clients run $90 a month ($1,080 a year), 20 clients run $190 a month ($2,280 a year), and 50 clients run $490 a month ($5,880 a year). Those totals are arithmetic on the vendor's rate, not figures it publishes.

CloseBot meters instead. On the Agency plan each message is billed at a flat $0.012 that you re-bill at your own markup. Ten clients sending 4,000 messages a month each is 40,000 messages, or $480 a month in message cost that you pass through at whatever rate you set. A quiet client costs nearly nothing, and a busy one costs more than a flat fee would have. Your clients top up a wallet that pays you through your Stripe account; you top up a wallet that pays CloseBot, and the gap between the two rates is your profit.

Which model is cheaper depends on message volume per client, and that is not something this guide can settle for you. The other tools in the category do not publish enough to settle it either: LaunchBay's page shows no plan names or prices, Asana lists its client management as Starter and Advanced plans with Timesheets and Budgets sold as an add-on but prints no figures, and IA Compa charges nothing separately for client access, folding it into a project or agency plan. Compare structures, not sticker prices.

👉 [See how the Agency plan's per-message billing works](https://app.closebot.com/a?fpr=li87)

## The portal your clients log into

Invited clients get an email with a link to create their portal account. Inside, they see three things: a dashboard showing how their agent is performing, a knowledge library where they upload resources for their own source, and an agent view where they can edit the source variables you defined for them.

That is the whole surface. Clients do not build flows, and they do not see your other accounts. Team members you invite can build agent flows and reach every area of the account except billing details. CloseBot moved agent creation to the agency side in V2 for a specific reason the company states plainly: when sub-clients could build their own bots, businesses broke things and agencies could not manage clients at scale.

If your clients want to see leads, conversations and bookings rather than agent settings, note that this portal is not a reporting suite. IA Compa takes the opposite approach for automation shops, giving the client a list of every automation, agent and campaign with its status, recent runs and reports by date range, plus buttons to pause, request a change or ask a question on the item itself.

## How much the AI decides without you

The useful question about any agency AI client portal is not whether the AI is capable but where its authority stops. CloseBot's line is drawn at configuration: the agent handles qualification and booking conversations, and the client can adjust the variables you exposed, nothing more. Re-billing, agent architecture and delivery decisions stay with you.

Other vendors draw the same line in different places, which is worth using as a checklist. Dora's AI asks clients for missing details on new requests and answers when someone mentions her; auto-assignment stays off until you switch it on, and every change she suggests in her chat panel waits for your click. Estimates, what gets delivered and decisions about the work stay with the team. IA Compa limits vendor access to a client account through a Login As session that ends on its own after an hour and logs each change under the person's name.

Ask any vendor three questions before signing: what does the AI do when nobody replies, who can approve on the client's side, and what stops a well-meaning client from breaking the setup. If a vendor cannot answer the third one, your team becomes the support desk.

👉 [Check what the current CloseBot plans include](https://app.closebot.com/a?fpr=li87)

## Who should not buy this

If your bottleneck is chasing files, feedback and approvals with no AI agent in the loop, CloseBot is more platform than you need. LaunchBay's pitch is exactly that job: a fully white-labeled portal with no logins or passwords where one link lands the client on their task, and the vendor's own case studies claim onboarding timelines compressed from four weeks to ten days (vendor-published, not independently verified). It publishes no prices, so budget a sales call.

If you need internal project management, gantt views and resource planning, none of these portals replace it. Dora says outright that it is the client side of agency work and suggests keeping your project tool for internal tasks. Asana covers that ground with AI Teammates for account health and brief-to-task conversion, priced as Starter and Advanced with a Timesheets and Budgets add-on, and it also prints no figures.

If you do not want to hold your own model API keys, V2 will not suit you. That requirement is what keeps the per-message rate low.

## Choosing by agency size

**One or two clients, testing an agent offer.** Stay on the Free plan. One hundred messages a month costs nothing and tells you whether the builder fits how you work.

**Five to twenty clients, reselling.** Go to Agency, not Business, because re-billing and white labeling only exist there. Model your message volume first: at $0.012 per message, a client sending 5,000 messages a month costs $60 in pass-through, so set your markup with that number in front of you.

**Clients with compliance requirements or very high volume.** Growth is the custom tier for SLAs, audits and volume pricing.

**Already running Asana or a similar PM tool internally.** Run CloseBot alongside it rather than instead of it, and let clients into the portal only for the agent view and their knowledge library.

Two checks before you enter a card: confirm how your own Agent Node usage is counted, since one message equals one segment unless you unlock the node's full tooling, at which point billing shifts to token costs and a single message can consume more than one segment. Then price your model provider bill for a realistic month, because that cost sits outside CloseBot entirely.

👉 [Compare the CloseBot plans and start on the free tier](https://app.closebot.com/a?fpr=li87)
