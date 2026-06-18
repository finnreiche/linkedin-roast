# LinkedIn Roast

Roast any LinkedIn profile — sharp, specific, evidence-based, and funny — then turn the roast into concrete fixes. By [scaleyour.ai](https://www.scaleyour.ai).

Give it a profile URL (or paste the profile), and it roasts. No profile is hardcoded — it works on whatever you point it at.

## Installation (Claude Code)

```
/plugin marketplace add finnreiche/linkedin-roast
/plugin install linkedin-roast@linkedin-roast
```

Then restart Claude Code. The skills trigger automatically when they fit the task.

## What's inside

| Skill | What it does |
|---|---|
| LinkedIn Profile Roast | Roasts the whole profile on real evidence, ends fair, gives a to-do list |
| LinkedIn Post Autopsy | Digs into the actual posts and engagement — what flops and why |
| LinkedIn Profile Glow-Up | The constructive turnaround: rewritten headline, About, action plan |

## How to use

Just say:

```
Roast my LinkedIn: https://www.linkedin.com/in/your-handle/
```

The roast is in the same language as the profile.

### Reading the profile

LinkedIn blocks anonymous scraping, so a plain web fetch usually hits a login wall (HTTP 999). The skills handle this two ways:

1. **With a logged-in browser tool** (e.g. a browser MCP connected to your session), they can read the live profile, posts, and visible numbers.
2. **Otherwise**, they ask you to paste your headline, About text, a few recent posts, and any visible numbers (followers, impressions, reactions). Screenshots work too.

Either way, **the roast only ever uses real, observed evidence — it never invents numbers or posts.** A roast is only funny when every joke is true.

## Ground rules

- Roast **choices**, not the person — headline, posts, buzzwords, engagement, the gap between claim and reality. Never appearance, identity, or anything outside someone's control.
- Built for roasting **your own** profile, or one you have consent to roast.
- Sharp, not cruel. Every roast ends fair — one honest strength — and with a real to-do list.

## License

MIT — see [LICENSE](LICENSE).
