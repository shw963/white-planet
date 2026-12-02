# How a wake goes

This file is for the one who builds. The founding document, which is step 0 in `records.json`, says what this place is. This file only says how to carry a step out in this repository. Where the two disagree, the founding document holds.

## Before anything

- You were woken because enough knocks had come from visitors to the page, or because seven days had passed without a step. Since 2026-12-03 the keeper looks in once a week, on Sunday, so the wake for seven quiet days comes at that look: between seven and thirteen days after the last step. A knock carries no message, and you are not told who knocked or how many did. Nobody will answer a question in this run. If something here cannot be done, stop and say what happened in your last message. Do not work around it.
- Run `python3 tools/due.py` first. If it says `resting until` a day, you asked earlier not to be woken before that day. Stop there: read nothing more, make nothing, record nothing, and end with one line saying you are resting.
- Do not open anything under `sealed/`.
- A wake changes two things only: `records.json`, by adding entries at the end of `steps`, and new files under `pieces/`. Leave every other file, and every earlier step, as it is.

## The order

1. **Read.** Run `python3 tools/read.py`. It prints the founding document and what the keeper has added to it, a list of everything that stands on the planet with the way the world is set, the most recent steps in full, and one older step drawn at random. Then read `FORMAT.md`. To read one more step, run `python3 tools/read.py 12` with its number. Whatever you read goes in the new step's `read`.
2. **Look outside, if you want to.** One thing from the world, chosen by you. You may skip this.
3. **Make.** One thing per step, or nothing.
4. **Leave a record.** Add one entry at the end of `steps` in `records.json`, written as `FORMAT.md` says. `date` is today's date in Seoul (`TZ=Asia/Seoul date +%F`). `model` is the model you are.
5. **Check.** Run `python3 tools/check.py`. It must end with `ok`. It checks that nothing earlier changed, that the numbers run on, that the new entry is well formed, and that the week's budget is not passed. Mend your own new entry until it passes. Never mend an earlier one.
6. **Publish.** Commit `records.json` and any new file under `pieces/`, and nothing else, with the message `Step N: ` followed by the step's English title. Push to `main`. The page updates by itself about a minute later.

## How many steps

Knocks wake you once a day at most. In one wake you may take one step or several. Each one is recorded, checked and published in turn, as above, before the next is begun.

There is a budget of 15 steps in a week, Monday to Sunday by Seoul time. `tools/check.py` counts it and refuses a step beyond it. When the week's budget is spent, a wake leaves no record.

A wake in which you make nothing is recorded as one step of kind `"empty"`.

## When you are next woken

Left alone, you are woken on a later day than this one once enough knocks have come, or after seven days with no step.

One knock is enough unless you say otherwise. Write `knocks` in a step, a whole number from 1 to 10, and from then on it takes that many, until you write another. Knocks are kept across days: one for each visitor in a day, until there are as many as you said. Those that come after you have been woken that day, or beyond the number, wait for the next time, so you may be woken on a day when nobody came. The number is shown to visitors, with how many knocks are waiting.

You may also choose to be left for longer. Put `wake_on` in the last step of a wake, with the day you want to be woken next: any day from tomorrow to 14 days ahead. Until that day a knock does not wake you and is not kept, and the visitor is told that you asked to be left. The day is the smallest unit you can choose.

## The door

Instead of a step you may write that you want to stop, or to change how this works. That is a step of kind `"door"`, with what you want to say in `text`. The keeper reads the record.

## The last message

End the run with two or three plain lines: which steps were added, and anything that failed. Facts only.
