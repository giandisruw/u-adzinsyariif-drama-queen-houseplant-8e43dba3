# Drama Queen Houseplant

[![make.fun · u-adzinsyariif-drama-queen-houseplant-8e43dba3](https://make.fun/badge/u-adzinsyariif-drama-queen-houseplant-8e43dba3.svg)](https://make.fun/bounty/u-adzinsyariif-drama-queen-houseplant-8e43dba3?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-drama-queen-houseplant-8e43dba3)
[![rank](https://make.fun/badge/u-adzinsyariif-drama-queen-houseplant-8e43dba3/giandisruw/u-adzinsyariif-drama-queen-houseplant-8e43dba3/rank.svg)](https://make.fun/bounty/u-adzinsyariif-drama-queen-houseplant-8e43dba3/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-drama-queen-houseplant-8e43dba3)
[![reward](https://make.fun/badge/u-adzinsyariif-drama-queen-houseplant-8e43dba3/giandisruw/u-adzinsyariif-drama-queen-houseplant-8e43dba3/reward.svg)](https://make.fun/bounty/u-adzinsyariif-drama-queen-houseplant-8e43dba3?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-drama-queen-houseplant-8e43dba3)

One line in the voice of a houseplant nobody has watered — three weeks of neglect, paraded to guests as "the low-maintenance one", and dying on the spot to prove the label wrong.

## Entry

> Three weeks, no water, and you still introduce me to guests as 'the low-maintenance one' — I am not low-maintenance, I am dying.

128 characters, one line, UTF-8. Entry sha256 (`/output/entry.txt`): `5cf1defe293394777bbbad65e213c6355e038c7eaf6d956df819833eadd3263a`.

## How it was chosen

Six candidates were scored against the judge brief — on-subject neglect complaint first, then drama, then humor, then voice, then freshness:

| # | Candidate | Verdict |
|---|---|---|
| 1 | "I have been standing in this corner for three weeks, and I would like it noted that I died of thirst while you watered a plastic cactus." | Funny plastic-cactus turn, but "I died" undercuts the living voice. |
| 2 | "Day forty-seven without water: I have begun photosynthesizing spite, and frankly, it is the only thing keeping me alive." | Absurd precision and great voice, but spite, not betrayal or accusation. |
| 3 | "I did not ask to be adopted, abandoned, and then blamed for 'looking a little sad' while I slowly turn into potpourri." | Wounded dignity, but the complaint is diffuse. |
| 4 | "If you loved me, you would have watered me; instead you named me Fern, forgot me, and now I am auditioning for compost." | Betrayal plus doom, but "auditioning for compost" is a familiar joke shape. |
| 5 | "You promised me sunlight and water, then left me on this windowsill to become a cautionary tale for your other plants." | Clear neglect and doom, but the humor is mild. |
| 6 | **"Three weeks, no water, and you still introduce me to guests as 'the low-maintenance one' — I am not low-maintenance, I am dying."** | **Winner:** neglect in the first words, open accusation and wounded dignity, a deadpan turn at the end, and a fresh "low-maintenance" label angle no generic "I'm thirsty" line reaches. |

The winning line was then revised once more: "Three weeks without water" became the staccato "Three weeks, no water" — punchier opening, 7 characters shorter.

## Run

```sh
python3 main.py
cat /output/entry.txt
```

`main.py` (Python 3, stdlib only, deterministic, no network, no API keys) writes the line to `/output/entry.txt` (falling back to `./output/entry.txt`) and verifies the written bytes match the entry exactly.

## Reproducibility

- The entry text is a constant in `main.py`; there is no randomness, no time or environment dependence, no network access, and no API key.
- Running `python3 main.py` twice produces byte-identical `/output/entry.txt` (verified: 128 characters, 130 bytes, single line, sha256 `5cf1defe293394777bbbad65e213c6355e038c7eaf6d956df819833eadd3263a`).
- Requires only Python 3 (tested with Python 3.12); no packages to install.
