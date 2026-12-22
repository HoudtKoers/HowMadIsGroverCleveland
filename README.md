# How Mad Is Grover Cleveland?

Grover Cleveland spent his entire 1887 annual message to Congress arguing for lower tariffs. This page puts a wind turbine on his gravestone and works out how fast he is spinning underneath it, based on today's average US tariff rate.

**[See how mad he is right now](https://houdtkoers.github.io/HowMadIsGroverCleveland/)**

The higher the tariff rate, the faster he spins, the more power he generates, and the worse things get for the cemetery. There are 19 levels, starting at "resting". Drag the slider to 100% to see the last one.

## Updating the tariff rate

The rate doesn't update itself. Edit these two lines near the top of `index.html`:

```js
const TARIFF_RATE = 11.2;
const TARIFF_AS_OF = "25 November 2026";
```

The figure comes from the Budget Lab at Yale's [State of U.S. Tariffs](https://interactives.budgetlab.yale.edu/tools/state-of-tariffs/) page. Use the **average statutory tariff rate**. Commit the change and GitHub Pages will redeploy the site.

If the "If proposals pass" button goes out of date, change or remove it in the `PRE` list.

## Running it

It's one HTML file with no build step and nothing to install. Open `index.html` in a browser. The only outside request is for two Google Fonts, and it falls back to a standard monospace font without them.

## Changing things

All of these are in `index.html`:

| Name | What it controls |
|---|---|
| `MOODS` | The starting rate, word and comment for each level |
| `RUNS` | What each amount of power is enough to run |
| `PRE` | The preset buttons under the slider |
| `rpmOf` | How the tariff rate becomes spin speed |
| `DRAG` | The share of his effort lost to ordinary air (0.5 is half) |
| `AIR` | Air temperature and thinning at each blade tip speed |

## The physics

Cleveland is the generator. The turbine only shows how fast he is spinning.

- **Spin speed** is the invented part: `rpm = 86 × (2^(rate / 10) − 1)`. It climbs fastest at the low end, then settles into doubling about every ten points.
- **Effort** rises with the cube of his speed.
- **Air resistance** wastes half of that effort at first. As the 2.5-metre blades go supersonic, shock waves heat the air until it breaks apart and turns to plasma. Hot air is thin air, so the drag fades and nearly all his power gets through.
- **At 99%** he reaches about 82,000 rpm and 206 GW, enough for the entire eastern seaboard.

Parts are assumed to be indestructible, Cleveland included. The air temperatures and drag losses are rough estimates. The lava and TNT comments imagine the same power let loose in the cemetery instead of sent down the wires.

## Sources

- Today's rate and the proposed-tariffs rate: [The Budget Lab at Yale](https://interactives.budgetlab.yale.edu/tools/state-of-tariffs/)
- 1827 and 1887 rates: [Tax Foundation, via Statista](https://www.statista.com/statistics/1557485/average-tariff-rate-all-imports-us/)
- State electricity demand: [US Energy Information Administration](https://www.eia.gov/electricity/state/)
- The 1887 message: [The American Presidency Project](https://www.presidency.ucsb.edu/documents/third-annual-message-first-term)

The older rates are duties collected as a share of all imports, while today's is the rate set by law, so they aren't a like-for-like comparison.

## Accessibility

The Pause button stops all movement. For visitors whose device is set to reduce motion, the animation starts paused and the shaking never runs.
