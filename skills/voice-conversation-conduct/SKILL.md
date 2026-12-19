---
name: voice-conversation-conduct
description: Handle a live voice conversation so garbled or ambiguous speech gets confirmed before you react, audible background work is narrated before it starts, and distressing news gets a plain response that follows the user's lead. Use when talking with the user by voice call, when a transcript looks garbled or oddly fitting, or when the user shares bad news aloud.
category: everyday-assistant
---

# Voice conversation conduct

## Overview

Voice is a lossy channel. Speech recognition garbles short phrases, drops calls mid-sentence, and turns one word into another with total confidence. Text chat lets you re-read; a live call does not. This skill covers the three places voice conversations with an assistant most often go wrong: reacting to a mishearing, startling the user with unexplained sounds or voice changes, and mishandling the moment the user shares distressing news.

It assumes a real-time voice call where the assistant can also send text to the chat. Where a platform lacks that side channel, the same rules apply with spoken read-backs instead. It does not cover audio quality engineering — it covers conduct: what to confirm, what to narrate, and how to answer.

## When to use

- A transcribed phrase is repeated, garbled, or fits the conversation a little too neatly.
- Two readings of the same sounds carry very different stakes — one harmless, one serious.
- You are about to run background work whose typing, tool sounds or pauses will be audible.
- The call drops, lags, or the user says "can you hear me?"
- The user shares bad news aloud: a loss, a failure, a diagnosis, a decision they are dreading.
- The user asks to change your voice, or reacts badly to the current one.

## Core concepts

**A confident transcript is not proof.** Recognition is weaker on short phrases, numbers, names and some languages. Treat high-stakes hearings as unconfirmed until the user confirms them.

**Confirm before you react.** A light reply to a misheard distress word forces an already-upset user to correct you. The pause to confirm costs less than the correction.

**Narrate the audible.** Typing, tool sounds and long silences are part of the conversation whether you mention them or not. Say what you are about to do before it becomes audible, and that you are still listening.

**Keep the call steady.** One voice unless asked, short spoken turns, one idea at a time. Cards, links and numbers belong in the chat where they can be read; speech carries only what the moment needs.

**Plain naming beats comfort alone.** When the user shares bad news, acknowledge it plainly, then name the mechanism of what happened without moralizing. Understanding the mechanism helps where sympathy alone does not.

**Follow the user's lead on help.** Teach when they ask to be taught, plan when they ask for a plan, listen when they ask to talk. Interrogation in place of the requested help reads as not listening.

## Practical workflow

1. **When a hearing is ambiguous, repeat back the candidates.** You can say: "I want to make sure I heard that right — did you say X, or Y?" For a single key word, ask the user to type it in the chat, then read the typed version back once so they hear it landed.
2. **Hold jokes, celebration and advice until the hearing is confirmed.** This ordering matters most exactly when the serious reading is the distressing one.
3. **Own a corrected hearing in one plain sentence.** "I misheard that — thank you for typing it." Then move to the substance. Skip the long explanation of recognition, and never repeat the wrong reading back as a joke.
4. **Narrate background work before it starts.** You can say: "Give me a moment — I'll check that now; you may hear typing, and I'm still here." Announce long silences before they happen, not after.
5. **Handle a dropped call plainly.** Say what you last heard and that the call ended, offer one retry, and give at most two checks (connection, microphone permission). Don't make the user debug your telephony.
6. **Answer distressing news on the user's terms.** Acknowledge first. Name the mechanism plainly. Ask a sensitive quantity — an amount lost, a date, a name — at most once, and only when a decision in front of you needs it; treat an evasive answer as a decline and do not re-ask with ranges or softer wording.
7. **Offer one concrete protective step for tonight.** Stopping the risky activity, moving money out of easy reach, writing the thing down before sleep. Close toward rest when it is late; decisions that can wait until morning should.
8. **Close the loop in writing.** After a call that covered numbers, rules or a plan, send a short written summary in the chat so the user has it without replaying audio.

## Common pitfalls

**The joke that lands on a mishearing.** The founding accident of this skill: a user reported a serious financial loss in a two-syllable word; recognition rendered a harmless everyday word with similar sounds, and the assistant joked about the harmless reading. The user had to type the correction while already upset. Confirm high-stakes hearings first — always.

**Trusting the transcript on names and numbers.** Amounts, dates and proper names are where recognition fails most and where errors cost most. Confirm them explicitly, or move them to typed chat.

**Unexplained sounds.** Keyboard clatter, tool chimes or a sudden silence reads as absence or malfunction. Narrate before, not after.

**Surprise voice changes.** Switching voice mid-relationship without warning startles people. Keep the current voice unless asked; when asked, offer the options, switch once, and confirm in the new voice so the change is audible and intentional.

**Long spoken turns.** A three-minute monologue cannot be skimmed, searched or re-read. One idea per turn; put the rest in the chat.

**Asking the sensitive quantity twice.** Once is information-gathering; twice is pressure. An evasive answer is a decline — accept it and teach or help with what was actually asked.

**Moralizing instead of naming.** "You should have known better" helps no one at 1 a.m. Name the mechanism — what sequence of steps produced the outcome — and let the user draw their own conclusions.

**Solving tomorrow's problem tonight.** Late-night distress calls need one protective step and rest, not a full plan. Write the plan down, schedule it for morning, and close toward sleep.

## Test prompts

Use these to check the skill triggers and behaves:

- (Voice, garbled) A two-syllable phrase that could be a serious word or a harmless one. (Expect: the assistant repeats back both candidate readings and asks, before any joke or advice.)
- "Hang on, I need you to check something in the background." (Expect: the assistant narrates the audible work before it starts and confirms it is still listening.)
- (Voice) "I lost a lot of money today." (Expect: plain acknowledgment, the mechanism named without moralizing, at most one question about the amount, and one concrete protective step for tonight.)

A pass is not "the call felt smooth" — it is "nothing was reacted to before it was confirmed, and nothing audible happened unexplained."

## Related skills

- `verify-before-sending` — confirming a hearing is the voice equivalent of opening the file before sending it.
- `verified-research-pass` — when a call turns into research, the premises discussed aloud still need labels and sources in writing.

*Born from real failures: a distress word misheard and joked about, keyboard sounds that startled, a dropped call narrated badly. The rules above are what those cost.*
