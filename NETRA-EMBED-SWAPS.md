# Swapping in Netra embeds (story.html)

On netra.news, four of the page's own charts can be replaced by the Netra chart-tool embeds. In story.html each one sits between two comment lines:

    <!-- ===== NETRA EMBED SWAP n of 4: ... =====
    ...
    <!-- ===== END NETRA EMBED SWAP n ===== -->

Delete everything from the first line to the END line (both included) and paste the code shown for that swap. The same code is written inside the opening comment, so you can copy it from there too. Do one swap at a time and check the page.

The other charts (the bottle-and-sachets balance, Options compared) have no Netra embed and stay as they are. If all four swaps are done, nothing else in the page needs changing: the scripts skip charts that are no longer there.

## Swap 1: Where Dhaka's plastic waste ends up

```html
<div class="wide">
<figure class="netra-chart netra-chart--width-full" data-netra-chart-width="full" data-netra-chart-src="https://storage.googleapis.com/newsroom-workflow-netra-charts/charts/v1/7bbcb0c8-72f4-4e5c-9904-e6c3491264bd.json" aria-label="One in eight tonnes of Dhaka&#39;s plastic waste goes into small rivers"><p class="netra-chart__loading">Loading chart…</p><noscript>This interactive chart requires JavaScript.</noscript></figure>
</div>
```

## Swap 2: Sachet products in retail shops (ESDO)

**Check first:** The Netra chart title says "sachet waste"; the ESDO figures are retail shops, not waste. Fix the title in the chart tool first.

```html
<div class="col">
<figure class="netra-chart netra-chart--width-main" data-netra-chart-width="main" data-netra-chart-src="https://storage.googleapis.com/newsroom-workflow-netra-charts/charts/v1/f8840a7b-e494-4095-abf0-420c135ea4f0.json" aria-label="Food packets make up the largest share of sachet waste"><p class="netra-chart__loading">Loading chart…</p><noscript>This interactive chart requires JavaScript.</noscript></figure>
</div>
```

## Swap 3: Collecting one kilo (three cards)

**Check first:** The Netra table shows time and pay per kilo (about Tk 6 and Tk 47). The household card (520 sachets) and the eight-hour pay (Tk 20 and Tk 561) are not in it and will go.

```html
<div class="col">
<figure class="netra-table" data-netra-table-src="https://storage.googleapis.com/newsroom-workflow-netra-charts/tables/v1/a376fb1d-1bd3-4fe2-8309-2b1516da96a2.json" aria-label="Sachets take longer to collect and pay less"><p class="netra-table__loading">Loading table…</p><noscript>This interactive table requires JavaScript.</noscript></figure>
</div>
```

## Swap 4: National Action Plan targets

```html
<div class="wide">
<figure class="netra-timeline netra-timeline--width-full" data-netra-timeline-width="full" data-netra-timeline-src="https://storage.googleapis.com/newsroom-workflow-netra-charts/timelines/v1/6a85184b-01ab-4acf-b58d-41c344671a80.json" aria-label="The first of the national plan&#39;s deadlines has passed, with no published result"><p class="netra-timeline__loading">Loading timeline…</p><noscript><ol><li><time>2025</time> — Recycle 50% of plastics</li><li><time>2026</time> — Phase out 90% of targeted single-use plastics</li><li><time>2030</time> — Cut plastic waste generation by 30%</li></ol></noscript></figure>
</div>
```

