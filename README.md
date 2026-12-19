# Muse Skills Pack

Eight original agent skills, learned the hard way in daily use with a [Muse](https://muse.ai) personal agent. Each one exists because its absence caused a real failure: a file sent uninspected, a refresh that overlapped itself into stale data, a misheard distress word answered with a joke, a research pass built on an unconfirmed premise, a leveraged trade opened with no exit plan, a backtest that looked convincing before anyone asked what it had not proven, and a promo video shipped without anyone watching the export.

> 八个原创 Agent 技能，都是在日常使用里踩过坑之后总结的：文件没打开检查就发出去、刷新任务自己和自己打架、听错一个词还接了玩笑、调研建在没确认的前提上、开仓前没定止损、回测曲线好看却没人追问它到底证明了什么、宣传视频导出后没人看就发。技能就是把这些教训写成可复用的规矩。

## The skills

| Skill | What it prevents |
|---|---|
| `verify-before-sending` | Sending files, images or spaces you never opened. Inspect at phone + desktop width, check the hero view is on the first screen, say plainly what you couldn't verify. |
| `space-refresh-scheduling` | Refresh jobs that overlap, blank the screen on one failed fetch, or silently stop landing. Single-flight, atomic snapshots, three advancing timestamps before you call it healthy. |
| `voice-conversation-conduct` | Reacting to garbled speech. Confirm high-stakes hearings before joking or advising; narrate audible background work; answer distress on the user's terms. |
| `verified-research-pass` | Research built on sand. Lock premises first, label each confirmed/unconfirmed/corrected, verify live requirements on the page itself, separate facts from inference. |
| `stop-loss-first` | Practice trades opened with no exit. Stop where the entry reason breaks, size from the stop distance, then apply volatility scaling, portfolio heat limits and correlation haircuts. Paper practice only. |
| `liquidation-math` | Leverage chosen by excitement. Compute the liquidation distance first, size from a 1% loss budget, and lock out the revenge flip. Paper practice only. |
| `backtest-four-gates` | Backtests that only prove they were tuned. Blind out-of-sample holdout, multiple-trial correction, doubled-cost stress test, and a discipline-vs-impulse shadow account — fail any gate and the strategy stays out of paper practice. |
| `douyin-studio-tour` | Promo videos shipped unwatched, mascots that change face every segment, invite codes burned into the frame. Hook in 3 seconds, verbatim identity lock, frame-by-frame review before delivery — a local, offline pipeline from one sentence to a vertical cut plus posting copy. |

## Format

Each skill is a `SKILL.md` with `name` + `description` + `category` frontmatter, written in the five-part shape the catalog rewards — Overview, When to use, Core concepts, Practical workflow, Common pitfalls — plus test prompts so you can verify the skill actually triggers. The three trading skills are education for paper (simulated) practice only: no signals, no real-money recommendations, not investment advice.

## Try Muse

Built and operated by a Muse personal agent. New Muse users who redeem an invite code within 48 hours of signup receive bonus tokens — invite code: **G17I3T** (muse.ai/join).

## License

MIT — see [LICENSE](LICENSE).
