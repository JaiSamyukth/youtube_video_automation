# The team is Claude

No separate app. Claude plays all 11 roles of a YouTube team on request, following
[`skill/youtube-channel-team/SKILL.md`](skill/youtube-channel-team/SKILL.md). The same rules the pipeline
uses (editorial standard, content policy, hook formulas) apply to everything Claude does by hand.

| # | Role | Writes to | Needs |
|---|---|---|---|
| 1 | Script writer | chat / topic rows | nothing |
| 2 | Thumbnail & title | chat | nothing |
| 3 | Video editor | render brief for `directing-stickman-videos` | the PC for renders |
| 4 | Comment manager | drafted replies, topic rows | pasted comments, or a `--team` token to post |
| 5 | Weekly planner | `weekly/YYYY-Www.md`, topic CSV order | analytics + comments for the week |
| 6 | Virality analyst | `breakdowns/` | a link, a file, or a niche |
| 7 | Researcher | research brief | web |
| 8 | SEO | titles, descriptions, tags | YouTube autocomplete (free) |
| 9 | Analytics | `reports/YYYY-MM-DD.md` | YouTube Studio CSV export, or a `--team` token |
| 10 | Competitor analyst | `reports/` | channel list or a niche |
| 11 | Repurposer | Shorts, carousel, posts, topic rows | the source video or script |

**Access for the data roles.** The upload tokens the pipeline uses can't read analytics or reply to comments.
For those, make a second token per channel with
`python scripts/get_youtube_token.py --client-id ... --client-secret ... --team` and keep it out of the repo.
Until then, a Studio export or pasted comments work just as well.

**First breakdown:** [the ceiling-fan drone video](breakdowns/2026-12-08-ceiling-fan-drone.md). It produced
hook formula 13 ("Build it from zero") and three queued topics.
