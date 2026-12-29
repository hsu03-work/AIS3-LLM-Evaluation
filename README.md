# AIS3 2026 · Evaluating six language models in a cybersecurity competition

How much does a leaderboard tell us about a model’s performance? Our team explored this question through **AIAD**, a round-based capture-the-flag (CTF) evaluation platform. Six language models competed under the same rules using a shared agent framework.

**My role** · I participated in team discussions about how to evaluate the models. This write-up summarizes the team’s design and my takeaways.

## How the comparison worked

| Component | Purpose |
| --- | --- |
| Shared agent framework | Give each model the same interface to reduce differences caused by the surrounding software. |
| Isolated environments | Keep each participant’s environment separate during the competition. |
| Round-by-round scoring | Track service availability, give partial credit for milestones and weight achievements by how rarely participants earned them. |
| Live dashboard | Show how standings changed across rounds so the team could review when scores diverged. |

## What I learned from the scoring design

Consider two models that finish with similar scores. One earns partial credit consistently across rounds. The other reaches a rare milestone once. A leaderboard can place them side by side even though their behavior differs substantially.

That example is illustrative. To interpret a real result, I would check **how often each model made progress**, **whether its service stayed available** and **how much of its score came from rare events**. I would also compare repeated runs before drawing a conclusion about reliability.

## Credits

AIAD was a team project at AIS3 2026. This public overview contains no private team code, challenge materials or experiment logs.
