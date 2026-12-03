# MatterLedger

Turn scattered contracts, meeting notes and project materials into a structure that both humans and AI agents can read — and a view you can regenerate at will.

## The story

A marketing team keeps its contracts in PDFs, its meetings in chat history, and its customer profiles in salespeople's heads. To answer a simple question — “what do we actually know about this company?” — someone has to search three group chats, two shared drives, and one person's memory.

Information is not missing. It is scattered. And scattered information is as good as gone: when one person leaves, the team starts over.

We built the first market-intelligence hub on MatterLedger in one evening. Contracts became JSON with original text, price and currency; meetings had to attach to a company; facts and inferences were separated; a single HTML view showed companies, contracts, line items, meetings and profile snapshots. The marketing team did not need to read a schema — they just put the materials in.

## What it does differently

Most documentation templates answer “where do I put this file?” MatterLedger answers “where do the information and its relationships live?”

- **Document layer for humans**: project record, workflows, decisions, module records.
- **Ontology layer for agents**: Company, Contract, LineItem, Interaction, ProfileSnapshot, and the relations between them.
- **View layer for people**: an HTML page, a table, or a checklist — regenerated as the question changes.

All three layers share the same facts. Change the material and the view follows; change the view and you do not rewrite the material. The view is a projection, not a second source of truth.

## Technical layer

- A DeepSeek Harness-inspired document governance layer: document / code / governance, with module records, decisions, workflows, rules and templates.
- A typed ontology: 6 object types and 9 relation types in the generic core; 5 additional objects for the market-intelligence case.
- A traceable transformation path: source → extraction → structured JSON → validation → ontology relations → view. Every step records source reference, batch, model/prompt version, schema version, confidence and validator result.
- A local CLI: `check`, `check --logic`, `context`, `impact`, `index`, `export`, `import`, `seal-archive`.
- No model API calls. No approval workflow, CMS or auto-publishing.

## Links

- Repository: https://github.com/dchao0115/matter-ledger
- SkillHub: https://skillhub.cn/skills/matter-ledger
- FAQ: docs/faq.md
- Comparison: docs/comparison.md
- Market-intelligence case: docs/market-intel-case.md

## License

Code MIT; documentation CC BY 4.0.
