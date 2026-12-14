# How one space became two errors

[Back to case studies](README.md) · [Evaluation harness design](../skills/evaluation-harness-design.md)

After I standardized the spelling in my Arabic speech recognition demo, the word scorer found two errors. The character scorer found none. Both were right.

I built a [Python evaluation harness](https://github.com/yabasha/arabic-stt-eval) that lets me change the spelling rules, compare results by dialect, and inspect exactly where two transcripts disagree.

## The missing space

Look at the end of [example lev-003](https://github.com/yabasha/arabic-stt-eval/blob/main/demo/demo.jsonl#L3). Both lines say "Can you send me the order number on WhatsApp?"

| Reference | [Comparison transcript](https://github.com/yabasha/arabic-stt-eval/blob/main/demo/demo-hypotheses.jsonl#L3) |
| --- | --- |
| ممكن تبعتلي رقم الطلب على الواتساب | ممكن تبعتلي رقم الطلب على الواتس اب |

The reference writes WhatsApp as one word, **الواتساب**. The other transcript splits it into two, **الواتس اب**. The word scorer counts one substitution and one insertion. The character scorer ignores spaces, so every letter matches.

## What changed the score?

I scored ten **synthetic transcript pairs** under four sets of rules. Here's how the raw scores compare with the scores after standard Arabic normalization. The hand-written pairs test the evaluator itself. They can't tell us how well a speech model performs.

| Measure | Raw | Standard |
| --- | ---: | ---: |
| Word errors in 64 words | 23 | 2 |
| Word error rate | 35.94% | 3.12% |
| Character error rate | 9.09% | 0.00% |

The standard rules treat **٥٠٠** and **500** as the same number and group common spelling variants. That leaves just the space in WhatsApp. [Inspect the full scoring report](https://github.com/yabasha/arabic-stt-eval/blob/main/demo/report/report.md).

## Where I stop

I'd count both spellings of WhatsApp as a match when checking which app the customer meant. I'd keep the difference visible when checking a transcript against a publication style guide.

There's a risk in going further. Dropping the final hamza turns **سماء**, meaning "sky", into **سما**, which can be a person's name. That's why I keep the original text alongside the score. I want a reviewer to see exactly what the scoring rule ignored.
