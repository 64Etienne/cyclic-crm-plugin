# Cyclic CRM

Work in Cyclic, a prospecting CRM for helicopter sales teams in Asia-Pacific, from Claude. The plugin bundles the Cyclic connector (a remote MCP server run by Cyclic, SASU EBO) and a skill that tells Claude in which order to use its tools. A Cyclic account is required: access is given by your company's Cyclic administrator; there is no public sign-up.

## What it does

- **Accounts and fleets**: target operators, lessors, maintenance shops, government air wings and brokers, with their aircraft from official civil-aviation registers, by country, segment or helicopter family.
- **People**: org charts, roles, reachable channels with their confidence, local time and the best moment to call.
- **Inventory and buyers**: aircraft for sale matched with operators that fly the same family; market size per family.
- **Market signals**: tenders, fleet changes and new operator certificates, each with its source link.
- **Outreach**: Claude gathers the context and saves a draft for you to review. The connector never writes to a prospect. Emails and calls are logged once you say they were sent.
- **Calls**: transcripts and dictated debriefs become a summary, next steps and tasks; changes to contact details are proposed for you to accept in Cyclic.
- **Daily work**: tasks, deals, colour labels, a journal of the day or week, and the messages waiting in your own Cyclic assistant.

The connector has 46 tools: 27 read-only and 19 that add or change records in your company's workspace. No tool deletes records. Four tools post to your own thread with the Cyclic assistant (WhatsApp when your company linked it, otherwise the in-app chat). JETNET and Cirium lookups only work when your company has connected its own subscription.

## Use it

After adding the plugin, connect Cyclic under Connectors on the plugin's page and sign in with your Cyclic account, then ask for example:

- "Which operators could buy the AW139 we have for sale, and who should I contact there first?"
- "Write a follow-up email to the chief pilot of this operator about EC135 options and save it as a draft in Cyclic."
- "What should I work on today? Show overdue tasks, new market signals and who I can call right now."

## Calls and recordings

Cyclic does not record calls and does not monitor anyone. A call transcript exists only if the user recorded the call with their own device (for example a voice recorder). Before recording, the user must tell the other participants and get their consent where the law requires it. Recordings marked personal are skipped: Cyclic keeps only their id, no text and no audio. If a user links their own WhatsApp, Cyclic logs the time, length and number of that user's calls, without audio.

## People listed in Cyclic: sources, legal basis, removal

- **Sources**: official civil-aviation registers and public tenders of Asia-Pacific, the public websites of the companies, the business-contact provider Lusha, and what users enter themselves.
- **What is held**: professional details only (name, role, work email and phone, LinkedIn page), within the workspace of the customer company that uses Cyclic.
- **Legal basis**: the customer company's legitimate interest in prospecting other professionals (GDPR art. 6(1)(f)).
- **Removal**: anyone listed can ask to be removed, or to no longer be contacted, by writing to etienne@elitetalents.fr. The request is passed to the company concerned and handled within one month; a person marked do-not-contact is never written to through Cyclic.

## Promotion in results

None. Results contain no advertising, no affiliate links and no promotion of the publisher.

## Data

The plugin runs nothing on your computer. The connector at https://cyclic-crm.pages.dev/api/mcp receives only the parameters of the tool Claude calls, and reads or writes only the workspace of your company: each company using Cyclic sees only its own data. It never reads Claude's conversations, memory or files. What is kept, where and for how long is in the privacy policy.

- Documentation: https://cyclic-crm.pages.dev/connecteur?lang=en
- Privacy policy: https://cyclic-crm.pages.dev/confidentialite?lang=en
- Support: etienne@elitetalents.fr

## License

MIT
