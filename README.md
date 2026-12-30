# pbloom explorer

An interactive toy model of one question: **if there is a pause on ASI development, does it raise or lower the chance that alignment is solved before ASI arrives?**

`pbloom` here means P(ASI arrives after alignment is solved). The tool lets you set your own beliefs with sliders and see the result. Every default is an illustration, not a forecast.

**Try it:** https://pato-desu.github.io/pbloom/

## The model

```
pbloom = sum over years t of  P(ASI arrives in t) x F(t)
```

`F(t)` is the chance alignment is already done by year `t` (the CDF of the alignment curve).

- **Difficulty sets timing.** Difficulty 0-100 maps to `2 x 40^(d/100)` years of normal-pace work.
- **ASI is bimodal too.** Today's paradigm is enough (default, most of the weight), or a new paradigm is needed and ASI comes later.
- **Alignment is bimodal.** An early technical crest plus a later crest that also needs political and human agreement (deployment time goes in the extra years). If you think alignment may come by default, lower the technical difficulty.
- **A pause is a slower clock, not a wall.** During the pause, progress runs at `1 / (1 + effect)` of normal speed (+100% = takes twice as long), separately for ASI and alignment. It never reaches zero, so leaks still happen.
- **Pause uncertainty.** "Chance the pause happens" blends the with-pause and no-pause worlds. Start and length uncertainty average over a bell-shaped spread of start years and lengths.
- **Three numbers.** `pbloom` (expected, depends on the chance the pause happens), `with pause` (if it happens) and `without pause`.
- **Uncertainty of the effect.** Each of the four pause effects has its own uncertainty, treated as independent of the others.
- **Four separate pause effects.** ASI (today's paradigm), ASI (new paradigm), technical alignment, political & human alignment. Positive values mean the pause slows that thing down; negative values mean it speeds it up.
- **Result:** a pause helps only if it makes ASI harder more than it makes alignment harder. Other settings change how much.

Not modelled: correlation between capabilities and alignment progress, multiple actors, pauses that end early or restart, partial credit for late alignment.

## Use and change it

One file, no dependencies, no build step. Open `index.html` in a browser. The assumptions live in the `MODEL` section of the script (about 40 lines). Scenarios are saved in your browser, and you can export PNG, CSV and JSON or share a link with your settings.

Ideas welcome: better pause dynamics, correlated timelines, multiple actors, fitting curves to published forecasts. Open an issue or a pull request.

MIT licensed.
