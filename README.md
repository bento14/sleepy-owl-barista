# One eye open, one heart crooked

[![make.fun](https://make.fun/badge/u-anhtan7d123-brewed-to-perfection-a-sleepy-owl-ce6116db.svg)](https://make.fun/competitions/u-anhtan7d123-brewed-to-perfection-a-sleepy-owl-ce6116db)
[![rank](https://make.fun/badge/u-anhtan7d123-brewed-to-perfection-a-sleepy-owl-ce6116db/bento14/sleepy-owl-barista/rank.svg)](https://make.fun/competitions/u-anhtan7d123-brewed-to-perfection-a-sleepy-owl-ce6116db)
[![reward](https://make.fun/badge/u-anhtan7d123-brewed-to-perfection-a-sleepy-owl-ce6116db/bento14/sleepy-owl-barista/reward.svg)](https://make.fun/competitions/u-anhtan7d123-brewed-to-perfection-a-sleepy-owl-ce6116db)

Bounty page: https://make.fun/bounty/u-anhtan7d123-brewed-to-perfection-a-sleepy-owl-ce6116db

An entry for the make.fun picture bounty about a tiny sleepy owl
barista pouring his first latte art. The owl wears a cream cafe
apron, keeps one eye wide with effort while the other loses the
fight and droops half-shut, feathers ruffled, tongue poking out.
He pours steamed milk from a steel jug into an oversized ceramic
mug, and the foam heart staring back is gloriously crooked: one
lobe huge, the other melted into a drooping squiggle.

`main.py` carries the finished picture, validates it against the
gate (whole PNG, exactly 1024x1024, 729,793 bytes, under 1 MiB,
sha256 pinned in the source), and writes it atomically to
`/output/entry.png`, falling back to `./output/entry.png` when
`/output` is not writable. Standard library only, no network,
same bytes on every run.

Run it with: `python3 -P -s main.py`
