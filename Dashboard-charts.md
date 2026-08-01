# Dashboard charts (ApexCharts)

Ready-to-paste dashboard cards for the excellent
[apexcharts-card](https://github.com/RomRider/apexcharts-card) (install it
via HACS → search "apexcharts"). **Every card on this page has been loaded
and tested in a real Home Assistant** — screenshots included.

All cards read one attribute: **`scores`** on `sensor.sems_rank`. It holds
**today and tomorrow** back to back (up to 48 hours), one entry per block:

```yaml
start, price, effective_price, pv, score, relative_score, rank
```

Because each day is ranked on its own, the `rank` line runs a fresh 1→24
for today and again for tomorrow (it resets at midnight). You get today's
earlier hours (a little history) on the left, and all of tomorrow once its
prices are published (~13:00 CET — before that the tomorrow half is
empty). One series per metric — no juggling two entities.

Copy a card, open your dashboard → **Edit** → **Add card** → **Manual**,
and paste.

Every card shows **the current hour's values as big coloured numbers at the
top**. Don't look for them in the legend at the bottom: that one always
shows a series' *last* point, which on a 48-hour chart is 23:00 tomorrow.
[Good to know](#good-to-know) explains the two settings that fix it.

## 1. Prices and rank

![Prices and rank](https://raw.githubusercontent.com/NoobOnTour024/HA-SEMS/main/assets/screenshots/card-prices-rank.png)

Two columns side by side per hour: blue = the all-in price you pay from the
grid, green = the effective price (what a kWh really costs you once your
solar is counted — it dips below zero on sunny days). The orange step line
is the rank, peaking at 24 on each day's best hour.

```yaml
type: custom:apexcharts-card
header:
  show: true
  show_states: true
  colorize_states: true
  title: SEMS — prices and rank
graph_span: 48h
span:
  start: day
now:
  show: true
  label: now
yaxis:
  - id: price
    min: ~0
    decimals: 2
  - id: rank
    opposite: true
    min: 0
    max: 24
    decimals: 0
apex_config:
  plotOptions:
    bar:
      columnWidth: 90%
series:
  - entity: sensor.sems_rank
    name: All-in price
    show:
      in_header: before_now
      legend_value: false
    unit: " €/kWh"
    type: column
    yaxis_id: price
    color: '#2a78d6'
    float_precision: 3
    data_generator: |
      return entity.attributes.scores.map((r) => [new Date(r.start).getTime(), r.price]);
  - entity: sensor.sems_rank
    name: Effective price
    show:
      in_header: before_now
      legend_value: false
    unit: " €/kWh"
    type: column
    yaxis_id: price
    color: '#1baf7a'
    float_precision: 3
    data_generator: |
      return entity.attributes.scores.map((r) => [new Date(r.start).getTime(), r.effective_price]);
  - entity: sensor.sems_rank
    name: Rank (24 = best)
    show:
      in_header: before_now
      legend_value: false
    unit: " "
    type: line
    yaxis_id: rank
    color: '#eda100'
    curve: stepline
    stroke_width: 3
    float_precision: 0
    data_generator: |
      return entity.attributes.scores.map((r) => [new Date(r.start).getTime(), r.rank]);
```

## 2. Price breakdown — what you pay vs what it really costs

![Price breakdown](https://raw.githubusercontent.com/NoobOnTour024/HA-SEMS/main/assets/screenshots/card-price-breakdown.png)

One stacked column per hour: the green part is the effective price, the
blue part on top is your solar advantage (the bit your panels let you
skip). Dark hours are almost all green; sunny hours have a small green
base — even below zero — and a big blue top.

```yaml
type: custom:apexcharts-card
header:
  show: true
  show_states: true
  colorize_states: true
  title: SEMS — price breakdown
graph_span: 48h
span:
  start: day
now:
  show: true
  label: now
apex_config:
  chart:
    stacked: true
series:
  - entity: sensor.sems_rank
    name: Effective price
    show:
      in_header: before_now
      legend_value: false
    unit: " €/kWh"
    type: column
    color: '#1baf7a'
    float_precision: 3
    data_generator: |
      return entity.attributes.scores.map((r) => [new Date(r.start).getTime(), r.effective_price]);
  - entity: sensor.sems_rank
    name: Solar advantage
    show:
      in_header: before_now
      legend_value: false
    unit: " €/kWh"
    type: column
    color: '#2a78d6'
    float_precision: 3
    data_generator: |
      return entity.attributes.scores.map((r) => [new Date(r.start).getTime(),
        r.price === null ? null : Math.round((r.price - r.effective_price) * 100000) / 100000]);
```

## 3. Score and sun

![Score and sun](https://raw.githubusercontent.com/NoobOnTour024/HA-SEMS/main/assets/screenshots/card-score-sun.png)

The score as columns (higher = better hour) with the solar forecast as a
soft area behind it — so you *see* why the score rises when the sun comes
out.

```yaml
type: custom:apexcharts-card
header:
  show: true
  show_states: true
  colorize_states: true
  title: SEMS — score and sun
graph_span: 48h
span:
  start: day
now:
  show: true
  label: now
yaxis:
  - id: score
    min: 0
    decimals: 0
  - id: pv
    opposite: true
    min: 0
    decimals: 1
series:
  - entity: sensor.sems_rank
    name: Score
    show:
      in_header: before_now
      legend_value: false
    unit: " pts"
    type: column
    yaxis_id: score
    color: '#1baf7a'
    float_precision: 1
    data_generator: |
      return entity.attributes.scores.map((r) => [new Date(r.start).getTime(), r.score]);
  - entity: sensor.sems_rank
    name: Solar forecast
    show:
      in_header: before_now
      legend_value: false
    unit: " kW"
    type: area
    yaxis_id: pv
    color: '#eda100'
    opacity: 0.25
    stroke_width: 2
    curve: smooth
    float_precision: 1
    data_generator: |
      return entity.attributes.scores.map((r) => [new Date(r.start).getTime(),
        r.pv === null ? null : r.pv / 1000]);
```

## 4. Appliance planner — rank with a top-5 line

![Appliance planner](https://raw.githubusercontent.com/NoobOnTour024/HA-SEMS/main/assets/screenshots/card-appliance-planner.png)

Just the rank, with a dashed line at 19.5: every column above it is a
**top-5 hour** of that day — where a "rank above 19" automation (see
[Example automations](Example-automations)) fires. Because each day is
ranked on its own, the line means the same thing on both days.

```yaml
type: custom:apexcharts-card
header:
  show: true
  show_states: true
  colorize_states: true
  title: SEMS — best hours for big appliances
graph_span: 48h
span:
  start: day
now:
  show: true
  label: now
yaxis:
  - min: 0
    max: 24
    decimals: 0
apex_config:
  annotations:
    yaxis:
      - y: 19.5
        borderColor: '#1baf7a'
        strokeDashArray: 4
        label:
          text: top-5 hours
          style:
            color: '#ffffff'
            background: '#1baf7a'
series:
  - entity: sensor.sems_rank
    name: Rank (24 = best)
    show:
      in_header: before_now
      legend_value: false
    unit: " "
    type: column
    color: '#2a78d6'
    float_precision: 0
    data_generator: |
      return entity.attributes.scores.map((r) => [new Date(r.start).getTime(), r.rank]);
```

> Using quarter-hour resolution? Rank runs 1–96; set the yaxis `max` to 96
> and the annotation `y` to ~77.5 (top-20 blocks ≈ top-5 hours).

## 5. Solar forecast vs actual production

![Solar forecast vs actual](https://raw.githubusercontent.com/NoobOnTour024/HA-SEMS/main/assets/screenshots/card-pv-forecast-vs-actual.png)

A **check-up card**: the orange area is the forecast SEMS is working with,
the blue line is what your panels actually produced. They should have the
same shape and roughly the same height; the blue line stops at *now*
because the future hasn't happened yet.

If the orange area sits structurally far below the blue line, the forecast
is under-reporting — and because SEMS blends prices with
`forecast ÷ installed capacity`, an under-reporting forecast quietly
shrinks the solar advantage on sunny hours. See
[the FAQ entry](FAQ#the-solar-forecast-looks-much-lower-than-what-my-panels-really-do)
for what to check.

You need **your own production sensor** for the blue line — whatever your
inverter integration provides (SolarEdge, Enphase, Growatt, SMA, a Shelly
EM, …). Replace `sensor.your_pv_power` below.

```yaml
type: custom:apexcharts-card
header:
  show: true
  show_states: true
  colorize_states: true
  title: SEMS — solar forecast vs actual
graph_span: 48h
span:
  start: day
now:
  show: true
  label: now
yaxis:
  - id: kw
    min: 0
    decimals: 1
series:
  - entity: sensor.sems_rank
    name: Forecast (used by SEMS)
    show:
      in_header: before_now
      legend_value: false
    unit: " kW"
    type: area
    yaxis_id: kw
    color: '#eda100'
    opacity: 0.2
    stroke_width: 2
    curve: smooth
    float_precision: 2
    data_generator: |
      return entity.attributes.scores.map((r) => [new Date(r.start).getTime(),
        r.pv === null ? null : r.pv / 1000]);
  # >>> Replace with your own inverter / production power sensor <<<
  - entity: sensor.your_pv_power
    name: Actual production
    show:
      legend_value: false
    unit: " kW"
    type: line
    yaxis_id: kw
    color: '#2a78d6'
    stroke_width: 2
    curve: smooth
    float_precision: 2
    extend_to: now
    group_by:
      func: avg
      duration: 1h
    # Your sensor reports Watts? Keep this line. Already kW? Delete it.
    transform: return x / 1000;
```

Two settings make this a *fair* comparison, so don't drop them:

- **`group_by: avg over 1h`** — the forecast is an hourly **average**, while
  your inverter sensor is the instantaneous power right now. Without the
  averaging the blue line spikes far above the orange area on every sunny
  minute and the forecast looks broken when it isn't.
- **`extend_to: now`** — apexcharts-card otherwise repeats the last known
  value all the way to the right edge, drawing a flat blue line across
  tomorrow as if you were producing at night.

## Rolling 24-hour view

Prefer one continuous window that always **starts at the current hour**
(no history, tail reaching into tomorrow morning)? Read the `scores_24h`
attribute of `sensor.sems_relative_score` instead of `scores` on
`sensor.sems_rank` — same fields, 24 forward-looking entries. To make the
axis shrink to exactly the known data, wrap the card in
[config-template-card](https://github.com/iantrich/config-template-card):

```yaml
type: custom:config-template-card
entities:
  - sensor.sems_relative_score
card:
  type: custom:apexcharts-card
  graph_span: >-
    ${ Math.ceil(new Date().getHours() + new Date().getMinutes()/60
       + states['sensor.sems_relative_score'].attributes.hours_available) + 'h' }
  # ... the rest of the card, series read attributes.scores_24h
```

## Good to know

- **The big coloured numbers at the top are the current hour** — that is
  what the `header` block does. The legend at the *bottom* deliberately
  shows names only, because apexcharts-card puts the series' **last**
  plotted value there: on a 48-hour card that is 23:00 tomorrow, not now.
  Two settings do the work, and both are already in every card above:

  ```yaml
  header:
    show_states: true      # turn the header into a live readout
    colorize_states: true  # in each series' own colour
  series:
    - show:
        in_header: before_now  # the value just before now, not the last one
        legend_value: false    # drop the misleading bottom number
  ```

  `in_header: before_now` (apexcharts-card v1.8.0+) exists precisely for
  charts that run into the future. **Only put it on series that actually
  do** — the ones with a `data_generator`. On a plain history series it
  reads `N/A`, which is why "Actual production" in card 5 does not have it:
  that series already ends at now, so its normal last value *is* current.
- **A series says `N/A`?** It has no value to show. Besides the
  `before_now` trap above, this happens to a series covering only tomorrow
  before tomorrow's prices are published (~13:00 CET). Cards from before
  v0.5.0 drew a separate `(today)` and `(tomorrow)` series per metric, so
  every `(tomorrow)` entry read `N/A` all morning. The cards on this page
  draw one continuous series that always contains today, so a value is
  always there — repaste them to be rid of the `N/A`.
  (SEMS never pads unknown blocks with `null`: unpublished blocks are
  simply absent from `scores`, which is why the gap in the chart is honest.)
- **`min: ~0` on a price axis** is a *soft* minimum (an apexcharts-card
  feature): the axis starts at 0, but stretches lower if the effective
  price goes negative. Without it the axis starts at the cheapest hour,
  which makes cheap hours look like zero-height columns.
- Everything refreshes at the start of each block (hour or quarter), and
  immediately when you move `number.sems_balance` — handy to see the
  effect of the slider live.
- Today's earlier hours are recomputed with your *current* settings;
  prices don't change retroactively, so they match what those hours were.
- Free-power hours push the score above 100 and the effective price below
  zero — both intentional, see
  [How the score works](How-the-score-works).
