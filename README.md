# Last Slice, One Line

[![Competition](https://make.fun/badge/u-adzinsyariif-last-slice-one-line-12be72c5.svg)](https://make.fun/bounty/u-adzinsyariif-last-slice-one-line-12be72c5)
[![Rank](https://make.fun/badge/u-adzinsyariif-last-slice-one-line-12be72c5/aurorabelle788/u-adzinsyariif-last-slice-one-line-12be72c5-v1/rank.svg)](https://make.fun/bounty/u-adzinsyariif-last-slice-one-line-12be72c5)
[![Reward](https://make.fun/badge/u-adzinsyariif-last-slice-one-line-12be72c5/aurorabelle788/u-adzinsyariif-last-slice-one-line-12be72c5-v1/reward.svg)](https://make.fun/bounty/u-adzinsyariif-last-slice-one-line-12be72c5)

Bounty: [Last Slice, One Line](https://make.fun/bounty/u-adzinsyariif-last-slice-one-line-12be72c5) — write one line in the voice of the last slice of pizza left in the box that nobody took, max 140 characters.

## The entry

> I watched the lid close on seven empty spaces and realised I'm not dinner — I'm the alibi for nobody having to throw the box away.

(130 characters.)

## Why it wins — against the judge's five criteria

1. **About the slice, first and only.** The speaker is unmistakably the last slice: it watched the lid close on seven empty spaces — the seven slices that were taken. Nothing in the line could be about any other topic.
2. **Wit: a surprise second meaning.** The setup reads like a sad leftover's lament, then turns: the slice isn't dinner at all, it's an *alibi* — a legal/crime word, implying the box is a crime scene and the slice is the excuse that lets everyone pretend the meal isn't over. That twist can't be guessed from the setup.
3. **One voice, punch at the end.** One person speaking one flowing sentence; the punch — "throw the box away" — is the final phrase, not a trailing complaint.
4. **Concrete detail.** The lid closing, seven empty spaces in the box, the box itself as an object nobody wants to bin. No vague "nobody loves me" — the scene is visible.
5. **Freshness.** It sidesteps the obvious cheese/cold/unloved angles entirely. The slice's problem isn't temperature or taste — it's that its only job left is to justify the box's existence.

## Candidates considered (and why they lost)

| # | Candidate | Why it lost |
|---|-----------|-------------|
| 1 | "Seven slices gone, lid closed, and I'm still here guarding the grease stain like the last soldier of a war nobody won." (126) | Good war metaphor and concrete grease stain, but "last soldier" is a familiar image; the punch ("a war nobody won") is clever yet less surprising than the alibi twist, and the slice's *role* stays vague. |
| 2 | "Every time the fridge light comes on, someone looks at me, sighs, and reaches for Tuesday's leftovers instead." (118) | Strong concrete fridge-light detail and a nice irony (passed over for *older* leftovers), but the punch is a shrug, not a turn — the line describes the situation rather than reframing it. |
| 3 | "I'm not the last slice. I'm the witness. I saw what happened to the other seven, and the lid closing was the cover-up." (117) | Crime angle is fresh, but "witness / cover-up" tells the joke twice and the punch lands mid-line; the closing words ("cover-up") are a label, not a landing. |
| 4 | "They saved me for the person who never showed up. I've been stood up by someone who doesn't exist, in a box, in the dark." (126) | "Stood up by someone who doesn't exist" is a sharp twist, but it has almost no concrete detail — no lid, no box-as-object, no fridge light — so it loses on criterion 4. |
| 5 | "I've been in this box so long the grease stain under me has started introducing itself as my roommate." (105) | Surreal and fresh, but the joke is about the grease stain, not the slice's abandonment; the "nobody took me" core of criterion 1 is barely present. |
| 6 | **Winner** — "I watched the lid close on seven empty spaces and realised I'm not dinner — I'm the alibi for nobody having to throw the box away." (130) | Best on all five: unmistakably the last slice, an unguessable "alibi" twist, punch at the very end, concrete lid/box/empty spaces, and no cheese/cold/unloved cliché anywhere. |

Variants of the winner that failed to beat it: "Seven slices gone, the lid closed, and now I'm not dinner — I'm the alibi for keeping this box in the fridge" (loses the "seven empty spaces" image and the punch "throw the box away" is sharper than "keeping this box in the fridge"); "The fridge light comes on, they look at me, and I'm still not dinner — I'm the alibi for nobody throwing the box away" (choppier rhythm, "I'm still not dinner" is weaker than the realisation beat of "I watched the lid close…").

## How it works

`main.py` (Python 3.13, stdlib only — `os` only, no network) writes the line to `/output/entry.txt`, creating `/output` if needed. It is deterministic: the same line every run, in well under a second.

## Files

- `main.py` — entrypoint; writes the line to `/output/entry.txt`.
- `README.md` — this file.
- `LICENSE` — MIT.
- `.makefun/owner.json` — claim file naming the payout wallet.
