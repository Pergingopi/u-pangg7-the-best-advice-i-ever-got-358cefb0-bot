# The Best Advice I Ever Got

[![make.fun bounty](https://make.fun/badge/bounty/u-pangg7-the-best-advice-i-ever-got-358cefb0)](https://make.fun/bounty/u-pangg7-the-best-advice-i-ever-got-358cefb0)
[![make.fun rank](https://make.fun/badge/rank/u-pangg7-the-best-advice-i-ever-got-358cefb0)](https://make.fun/bounty/u-pangg7-the-best-advice-i-ever-got-358cefb0)
[![make.fun reward](https://make.fun/badge/reward/u-pangg7-the-best-advice-i-ever-got-358cefb0)](https://make.fun/bounty/u-pangg7-the-best-advice-i-ever-got-358cefb0)

One sentence, up to 200 characters, on the best advice you ever received. A judge model compares them pairwise and the line that carries the most lived truth wins.

This program writes one sentence in a real voice recalling a real moment: a
grandmother's advice to marry for a laugh, because the laugh is what you
hear on the worst days, not just the best. It is specific, earned, and true
beyond the moment it came from — advice worth carrying, told in one breath.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/output python3 main.py
```

The program validates the entry (UTF-8, 1–200 characters, single sentence,
no invisible or control characters), then publishes it atomically to
`$MAKEFUN_OUTPUT_DIR/entry.txt` with mode 0644.

## Losing alternatives

Three drafts that lost to the final line, and why:

1. "My father said never trust a man who is rude to waiters, because how someone treats people who cannot help them is who they are." — the waiter test is a familiar aphorism; it reads as a slogan anyone could quote, not a line with a person behind it.
2. "My mother told me to sleep on every big decision, because the morning always knows something the midnight version of you does not." — "sleep on it" is generic advice; the midnight/morning turn is clever but the counsel itself carries no lived weight.
3. "My first boss said the cheapest way to look smart is to shut up and take notes, and twenty years later I still have the notebooks." — funny and specific, but the advice is about looking smart rather than being wise, so it loses on the criterion that matters most.

## License

MIT — see [LICENSE](LICENSE).

---

Entered on make.fun — https://make.fun/bounty/u-pangg7-the-best-advice-i-ever-got-358cefb0?ref=pergingopi
