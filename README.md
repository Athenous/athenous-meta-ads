# Athenous for Meta Ads

Facebook and Instagram ads: account review, creative fatigue, results drop, audience and structure check, and creative test plan. Paste your exports and get a short answer first, then the evidence behind it. No account is needed.

Athenous is independent of Meta. Meta does not make, sponsor or endorse this plugin.

## What you can ask

- "Audit my Facebook and Instagram ads for the last 28 days."
- "Which ads are worn out?"
- "My cost per lead doubled last week. What happened?"
- "Do I have too many ad sets?"
- "Plan the next three creative tests."

## Skills

| Skill | What you get |
| --- | --- |
| `meta-ads-account-review` | Problems ranked by the money they touch, and three next steps |
| `meta-ads-creative-fatigue` | Each ad marked tired, watch, healthy or too early |
| `meta-ads-results-drop` | The most likely cause of a fall, and what to check first |
| `meta-ads-audience-structure` | Which ad sets to merge, exclude or keep |
| `meta-ads-creative-test` | A test with one question, a budget and a stop rule |

## What you need

Meta Ads Manager exports (CSV or pasted tables). Each skill lists the columns it uses. Remove names, emails and phone numbers of people before you paste a file.

The skills read and write text. They do not change your ads, budgets or website.

## Install

In Claude, open Plugins and search for "Athenous". In Claude Code:

```
/plugin marketplace add Athenous/athenous-meta-ads
/plugin install athenous-meta-ads@athenous-meta-ads
```

## Connect Athenous (optional)

The plugin includes the hosted Athenous connector at `https://mcp.athenous.io/mcp`. It stays off until you sign in and choose one workspace. There is no API key to paste.

- **Reads:** with it, a skill can read the campaigns and results already synced to your workspace instead of an export. This needs an API, Pro, Agency or Enterprise plan.
- **Does not read:** learning status, quality rankings, attribution settings, audience overlap. For these you still need an export.
- **Other tools:** all Athenous plugins share one connector, so it has more tools than this plugin uses. After you approve a preview, some can save drafts, notes and research. On API, Agency and Enterprise plans, one can publish a Meta campaign, which can start ad spend, only after a person approves that exact campaign in Athenous. No skill in this plugin saves or publishes anything.

Without a connection, the plugin sends nothing to Athenous. It has no scripts and no tracking.

## Links

- [Athenous](https://athenous.io/skills/?utm_source=github&utm_medium=repository&utm_campaign=athenous-meta-ads)
- [Connector documentation](https://developers.athenous.io/mcp)
- [Privacy policy](https://athenous.io/privacy-policy/)
- [Support](https://athenous.io/contact/)

## License

The text of this plugin is licensed under [CC BY 4.0](LICENSE). You may use and adapt it, also for paid work, if you credit Athenous. The license does not cover the Athenous name and icon. Other product names belong to their owners.
