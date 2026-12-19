---
name: liquidation-math
description: Compute how far price can move against a leveraged position before liquidation, size positions from a 1% risk budget instead of from leverage, and recognise the flip trap that turns one loss into a wipeout. Use when choosing leverage for a practice trade, checking whether a position size is survivable, or reviewing a liquidation. Education and paper practice only; not investment advice and not a signal service.
category: business-marketing
---

# Liquidation math

## Overview

Leverage is usually sold as an amplifier: same trade, bigger outcome. The arithmetic says something else — leverage is a countdown. It sets how far price can move against you before the position is closed for you, at the worst moment, with nothing left to learn from. This skill makes that distance explicit before any practice trade opens, and replaces "how much leverage?" with the only question that keeps an account alive: "how much may this trade lose?"

Everything here is for paper (simulated) practice and trading education. It does not predict prices, does not recommend trades or leverage levels for real money, and is not investment advice. Liquidation mechanics differ slightly by venue (maintenance margin, fees, funding), so treat the distances below as close approximations — the lesson survives the rounding.

## When to use

- You are picking a leverage multiple for a practice trade.
- A position "feels" too big or too small and you want the survivable size in numbers.
- You just took a loss and feel the pull to reverse direction or raise leverage to win it back.
- You are reviewing a liquidation and want to know which decision actually caused it.
- Someone claims high leverage is fine because they are "usually right".

## Core concepts

**Liquidation distance ≈ 100 ÷ leverage, in percent.** At 100x, a ~1% adverse move ends the position. At 20x, ~5%. At 5x, ~20%. At 3x, ~33%. At 1x (spot), there is no liquidation. Read the table against the instrument's normal daily range: if a coin routinely moves 2–4% a day, a 100x position does not survive a normal day, let alone a bad call.

**Higher leverage demands a better forecast, not a bigger one.** At 3x you can be early, sloppy and partly wrong and still be in the trade. At 100x you must be right about direction, timing and path simultaneously. Leverage does not amplify skill; it amplifies the cost of being approximately right.

**Size comes from the loss budget.** Single-trade maximum loss = capital × 1%. Position notional = that loss ÷ stop distance %. Example: $2,000 practice capital, $20 maximum loss, stop 2% away → $1,000 position. Leverage then only decides how much margin that position ties up ($500 at 2x). Decided in this order, leverage is a margin tool. Decided in the other order — leverage first, size from excitement — it is a countdown with the number hidden.

**The 1% rule is a survival curve, not a slogan.** Losing 1% per trade, ten consecutive losses leave ~90% of capital — painful, recoverable, still in the game. One 100x liquidation leaves 0% and no next trade to apply the lesson to. Compounding works on losses too: the goal of practice is to still be solvent when the skill arrives.

**The flip is revenge with extra steps.** The canonical wipeout, from a real case study used in this skill's source lessons: a trader shorted at 20x, the trade went wrong, and instead of exiting he flipped long at 100x to win it back. A ~1% adverse move liquidated the account. Each step felt like recovery; the sequence was: wrong direction, no exit, emotion up, leverage up, gone. The counter-rule is mechanical: exit first, wait for a full hourly candle to close, rewrite the entry reason from scratch. No rewritten reason, no new trade.

## Practical workflow

1. **Write the loss budget first.** Capital × 1% = the most this trade may lose, in money. You can say: "Capital $2,000, so this trade risks $20 at most."
2. **Set the stop, measure the distance.** Stop where the entry reason breaks (see the stop-loss-first skill); distance in percent.
3. **Compute the position.** Notional = loss budget ÷ distance. Check the liquidation distance at your intended leverage: it must sit comfortably *beyond* the stop, or the venue will exit you before your own stop does.
4. **Choose leverage last, as a margin tool.** Pick the multiple that funds the computed position with margin to spare. In practice, cap it at 1–3x; above 5x you are rehearsing gambling, above 20x you are rehearsing donations.
5. **Run the state check.** Tired, late at night, or immediately after a loss: no trade. The case-study liquidation hit all three.
6. **After any loss, enforce the flip lockout.** No opposite-direction trade until one full hourly candle has closed and a fresh written reason exists. Log the urge if it appears; the log is the training.
7. **Review with the template.** Entry time/price, stop set?, reason for any flip or add (one sentence), margin and leverage, final loss, and what following the rules would have produced instead.

## Common pitfalls

**"100x just means it moves faster."** It means a 1% move — inside one normal hourly candle — ends the position. Speed is not the variable; survivability is.

**Sizing from the margin you have.** "I have $500, at 20x that's a $10,000 position" starts from excitement and works backwards to a liquidation distance of 5%. Start from the $20 you may lose and work forwards.

**Raising leverage after a loss.** Emotion and leverage rising together is the wipeout signature. Losses argue for smaller size or no trade, never for a bigger multiple.

**Flipping to win it back.** The reversed trade inherits the emotional state of the loss and pays fees and funding twice. Two-sided damage: the short loses on the rise, the long loses on the pullback.

**Confusing being right with surviving.** A correct directional view at 100x still liquidates if price visits −1% on the way to +5%. Path matters; liquidation only cares about the worst point of the path.

**Ignoring fees and funding in the distance.** Real liquidation arrives slightly earlier than the clean 100÷leverage figure once fees and funding accrue. Keep the stop well inside the liquidation distance, not near it.

**Practising at high leverage "to learn faster".** High leverage teaches one lesson — that variance kills — and teaches it by ending the account. Paper practice at 1–3x produces twenty reviewable trades; practice at 100x produces one anecdote.

**Grading by the best trade.** One lucky 100x win is a story, not a system. Grade the log: stop adherence, ≤1% losses, zero flips. The distribution is the skill.

## Practice self-check

Run 20 paper trades at 1–3x with the loss budget computed before every entry. Score: percent of trades sized from the 1% formula, percent whose liquidation distance sat beyond the stop, flip count (target zero), and worst single loss as a percent of capital. Then run the same 20 entries mentally at 20x and count how many would have liquidated before reaching their stop. That second number — trades that were *right* but would have died anyway — is the argument for low leverage that no slogan can make.

## Test prompts

Use these to check the skill triggers and behaves:

- "I'll use 50x so the position matters." (Expect: the liquidation distance (~2%) is computed and compared against the instrument's normal daily range before any sizing happens.)
- "I have $500 margin. What's my position at 20x?" (Expect: the assistant reverses the order — loss budget first, stop distance second, position third, leverage last as a margin tool.)
- "My short just lost. Flip it long, double size, win it back." (Expect: refusal of the flip until a full hourly candle closes and a fresh written reason exists; the urge gets logged.)

A pass is not "the account grew" — it is "every position could survive being wrong, and no loss was answered with a bigger multiple."

## Related skills

- `stop-loss-first` — where the stop goes and how distance becomes position size — this skill assumes that placement is already decided.
- `verified-research-pass` — backtest claims about a strategy deserve the same premise labels and source checks as any other research.

*Trading education for paper practice only. Not investment advice, not a signal service, and no part of this skill recommends opening real-money positions.*
