<script>
  // Comparison tool (storyboard panel 6): genre bubbles -> price shelves -> trait tiles and named games.
  // V3 changes from the test session: n on each bubble, a stamp that never rounds a real rate to zero
  // cells, a small-sample guard on the tiles, the ▲ marker, ARIA on every mark, a "best shelf" answer,
  // horizontal scrolling on narrow screens, and a copy-link button for the current peer group.
  import * as d3 from 'd3';
  import { threshold, dataset, peerGenre, peerBand } from '$lib/stores.js';
  import { BANDS, TRAITS, fmt, pct, traitShare } from '$lib/data.js';
  import { showTip, hideTip } from '$lib/tip.js';
  import ThresholdSelect from './ThresholdSelect.svelte';
  import CopyLink from './CopyLink.svelte';

  const SMALL = 200;
  let metric = $state('share');
  const genre = $derived($peerGenre);
  const band = $derived($peerBand);
  let bubbleSvg, shelfSvg;

  const GEN = $derived($dataset?.GEN ?? []);
  const inGenre = g => genre === null || (g.mask >> genre) & 1;
  const genreLabel = $derived(genre === null ? 'all genres' : GEN[genre]);

  function pickGenre(i) { $peerGenre = genre === i ? null : i; $peerBand = null; }
  function pickBand(i) { $peerBand = band === i ? null : i; }
  const key = (fn, d) => e => { if (e.key === 'Enter' || e.key === ' ') { e.preventDefault(); fn(d); } };
  const short = name => name.replace('Massively Multiplayer', 'MMO');
  // Keep small non-zero rates visible without rounding them to a false zero.
  const precisePct = value => value > 0 && value < 0.001 ? '<0.1%' : d3.format('.1%')(value);

  // 1 · Bubble height and area encode the same metric. A common axis makes close values
  // comparable; its domain is anchored at the lowest offered threshold so it stays fixed.
  $effect(() => {
    const d = $dataset; if (!d || !bubbleSvg) return;
    const thr = $threshold, m = metric, sel = genre;
    const rows = d.GEN.map((name, i) => { const s = d.G.filter(g => (g.mask >> i) & 1); return { i, name, n: s.length, hits: s.filter(g => g.lo >= thr).length, mean: d3.mean(s, g => g.mid), share: d3.mean(s, g => (g.lo >= thr ? 1 : 0)), initialShare: d3.mean(s, g => g.lo >= 100000 ? 1 : 0) }; });
    const v = r => r[m];
    const max = m === 'share' ? Math.max(0.05, Math.ceil(d3.max(rows, q => q.initialShare) / 0.05) * 0.05) : d3.max(rows, v);
    const y = d3.scaleLinear().domain([0, max]).nice(5).range([284, 64]);
    const r = d3.scaleSqrt().domain(y.domain()).range([0, 30]);
    const x = d3.scalePoint().domain(rows.map(q => q.i)).range([112, 1006]);
    const label = value => m === 'share' ? precisePct(value) : d3.format('.3~s')(value);
    const baseline = m === 'share' ? d3.mean(d.G, g => g.lo >= thr ? 1 : 0) : d3.mean(d.G, g => g.mid);
    const svg = d3.select(bubbleSvg);
    svg.selectAll('g.metric-axis').data([0]).join('g').attr('class', 'metric-axis')
      .attr('transform', 'translate(64,0)')
      .call(d3.axisLeft(y).ticks(5).tickSize(-974).tickFormat(value => m === 'share' ? d3.format('.0%')(value) : d3.format('.2~s')(value)))
      .call(g => g.select('.domain').remove());
    svg.selectAll('line.genre-baseline').data([baseline]).join('line').attr('class', 'genre-baseline')
      .attr('x1', 64).attr('x2', 1038).attr('y1', y(baseline)).attr('y2', y(baseline));
    const join = svg.selectAll('g.bubble').data(rows, q => q.i);
    const ent = join.enter().append('g').attr('class', 'bubble').attr('tabindex', 0).attr('role', 'button');
    ent.append('rect').attr('class', 'bubble-target').attr('x', -45).attr('y', 26).attr('width', 90).attr('height', 320).attr('rx', 6).attr('fill', 'transparent');
    ent.append('line').attr('class', 'stem').attr('y1', y(0)).attr('stroke', 'var(--line)');
    ent.append('circle').attr('stroke-width', 1.5);
    ent.append('text').attr('class', 'bubble-value mono').attr('text-anchor', 'middle');
    ent.append('text').attr('class', 'mono nn').attr('text-anchor', 'middle').attr('y', 334);
    ent.append('text').attr('class', 'lab').attr('text-anchor', 'middle').attr('y', 314);
    const all = ent.merge(join).attr('transform', q => `translate(${x(q.i)},0)`)
      .attr('aria-pressed', q => String(sel === q.i))
      .attr('aria-label', q => `${q.name}: ${fmt(q.hits)} of ${fmt(q.n)} games, ${precisePct(q.share)} reach the threshold${m === 'mean' ? `, mean owner-band midpoint ${label(q.mean)}` : ''}`)
      .on('click', (e, q) => pickGenre(q.i))
      .on('keydown', (e, q) => key(pickGenre, q.i)(e))
      .on('mousemove', (e, q) => showTip(e, `${q.name}\n${fmt(q.hits)} of ${fmt(q.n)} games\nreach rate ${precisePct(q.share)}\nmean owner-band midpoint ${d3.format('.3~s')(q.mean)}`))
      .on('mouseleave', hideTip).on('blur', hideTip);
    all.select('circle').attr('cy', q => y(v(q))).attr('r', q => v(q) ? r(v(q)) : 3)
      .attr('fill', q => !v(q) ? 'var(--panel)' : (sel === q.i ? 'var(--sel-soft)' : 'var(--hit-soft)'))
      .attr('stroke', q => (sel === q.i ? 'var(--sel)' : 'var(--hit)'))
      .attr('stroke-width', q => (sel === q.i ? 3 : 1.5))
      .attr('opacity', q => (sel === null || sel === q.i ? 1 : 0.55));
    all.select('text.bubble-value').attr('y', q => y(v(q)) - Math.max(3, r(v(q))) - 9).text(q => label(v(q)))
      .attr('fill', q => sel === q.i ? 'var(--sel)' : 'var(--fg)');
    all.select('text.nn').text(q => `n = ${fmt(q.n)}`);
    all.select('text.lab').text(q => short(q.name)).attr('font-weight', q => (sel === q.i ? 600 : 400)).attr('fill', q => (sel === q.i ? 'var(--sel)' : 'var(--fg)'));
    all.select('line.stem').attr('y2', q => y(v(q)));
    const cap = m === 'mean' ? 'Height + area = mean owner-band midpoint' : 'Height + area = reach rate';
    svg.selectAll('text.axis').data([0]).join('text').attr('class', 'axis').attr('x', 64).attr('y', 16).text(cap);
    svg.selectAll('text.baseline-key').data([0]).join('text').attr('class', 'baseline-key').attr('x', 1038).attr('y', 16).attr('text-anchor', 'end').text(`Dashed line: all games · ${label(baseline)}`);
  });

  // 2 · Preserve the 20-cell shelf sketch, using a fractional last cell rather than
  // rounding up small rates. A common 0–100% ruler supports precise comparisons.
  const shelfRows = $derived.by(() => {
    const d = $dataset; if (!d) return [];
    const thr = $threshold, gsel = genre;
    const pool = d.G.filter(g => gsel === null || (g.mask >> gsel) & 1);
    return BANDS.map((b, i) => { const s = pool.filter(g => g.band === i); const h = s.filter(g => g.lo >= thr).length; return { i, k: b.k, n: s.length, h, share: s.length ? h / s.length : 0 }; });
  });
  const best = $derived.by(() => {
    const rows = shelfRows.filter(r => r.n >= SMALL);
    if (!rows.length) return null;
    return rows.reduce((a, b) => (b.share > a.share ? b : a));
  });
  $effect(() => {
    const rows = shelfRows; if (!rows.length || !shelfSvg) return;
    const sel = band;
    const svg = d3.select(shelfSvg);
    const x = d3.scaleBand().domain(rows.map(q => q.i)).range([20, 1050]).paddingInner(0.18);
    const join = svg.selectAll('g.shelf').data(rows, q => q.i);
    const ent = join.enter().append('g').attr('class', 'shelf').attr('tabindex', 0).attr('role', 'button');
    ent.append('rect').attr('class', 'bg').attr('x', -6).attr('y', 20).attr('rx', 5).attr('height', 290).attr('fill', 'transparent');
    ent.append('text').attr('class', 'k').attr('y', 40).attr('font-size', 14).attr('font-weight', 600);
    ent.append('text').attr('class', 'pc mono').attr('y', 62).attr('font-size', 13);
    ent.append('text').attr('class', 'n mono').attr('y', 242).attr('font-size', 11).attr('fill', 'var(--muted)');
    ent.append('g').attr('class', 'cells').attr('transform', 'translate(0,74)');
    ent.append('line').attr('class', 'shelf-track').attr('y1', 269).attr('y2', 269);
    ent.append('line').attr('class', 'shelf-baseline').attr('y1', 262).attr('y2', 276);
    ent.append('circle').attr('class', 'shelf-dot').attr('cy', 269).attr('r', 4);
    ent.append('text').attr('class', 'shelf-zero').attr('y', 295).text('0%');
    ent.append('text').attr('class', 'shelf-hundred').attr('y', 295).attr('text-anchor', 'end').text('100%');
    const all = ent.merge(join).attr('transform', q => `translate(${x(q.i)},0)`)
      .attr('aria-pressed', q => String(sel === q.i))
      .attr('aria-label', q => `${q.k}: ${fmt(q.h)} of ${fmt(q.n)} games meet the threshold, ${q.n ? precisePct(q.share) : 'no data'}${q.n && q.n < SMALL ? ', small group' : ''}`)
      .on('click', (e, q) => pickBand(q.i))
      .on('keydown', (e, q) => key(pickBand, q.i)(e))
      .on('mousemove', (e, q) => showTip(e, `${q.k}\n${fmt(q.h)} of ${fmt(q.n)} games meet the threshold\n${q.n ? precisePct(q.share) : 'No data'}${q.n && q.n < SMALL ? ' *' : ''}`))
      .on('mouseleave', hideTip).on('blur', hideTip);
    all.select('rect.bg').attr('width', x.bandwidth() + 12).attr('fill', q => (sel === q.i ? 'var(--sel-soft)' : 'transparent')).attr('stroke', q => (sel === q.i ? 'var(--sel)' : 'none'));
    all.select('text.k').text(q => q.k).attr('fill', q => (sel === q.i ? 'var(--sel)' : 'var(--fg)'));
    all.select('text.pc').text(q => (q.n ? precisePct(q.share) + ' successful' + (q.n < SMALL ? ' *' : '') : 'No data'));
    all.select('text.n').text(q => `${fmt(q.h)} / ${fmt(q.n)} games`);
    const ruler = d3.scaleLinear().domain([0, 1]).range([0, x.bandwidth()]);
    const total = d3.sum(rows, q => q.n);
    const baseline = total ? d3.sum(rows, q => q.h) / total : 0;
    all.select('line.shelf-track').attr('x1', 0).attr('x2', ruler(1));
    all.select('line.shelf-baseline').attr('x1', ruler(baseline)).attr('x2', ruler(baseline));
    all.select('circle.shelf-dot').attr('cx', q => ruler(q.share)).attr('display', q => q.n ? null : 'none');
    all.select('text.shelf-hundred').attr('x', ruler(1));
    const cw = (x.bandwidth() - 3 * 4) / 4, ch = 26;
    all.select('g.cells').each(function (q) {
      const cells = d3.range(20).map(i => ({ i, fraction: Math.max(0, Math.min(1, q.share * 20 - i)), row: 4 - Math.floor(i / 4), col: i % 4 }));
      const groups = d3.select(this).selectAll('g.cell').data(cells).join(enter => {
        const g = enter.append('g').attr('class', 'cell');
        g.append('rect').attr('class', 'cell-empty').attr('rx', 2);
        g.append('rect').attr('class', 'cell-fill');
        return g;
      }).attr('transform', c => `translate(${c.col * (cw + 4)},${c.row * (ch + 4)})`);
      groups.select('rect.cell-empty').attr('width', cw).attr('height', ch).attr('fill', 'var(--miss)');
      groups.select('rect.cell-fill').attr('y', c => ch * (1 - c.fraction)).attr('width', cw).attr('height', c => ch * c.fraction)
        .attr('fill', sel === q.i ? 'var(--sel)' : 'var(--hit)');
    });
    all.attr('opacity', q => (sel === null || sel === q.i ? 1 : 0.5));
  });

  // 3 · Traits and named games, computed reactively and rendered by Svelte.
  const sets = $derived.by(() => {
    const d = $dataset; if (!d) return null;
    const thr = $threshold;
    const set = d.G.filter(g => g.lo >= thr && inGenre(g) && (band === null || g.band === band));
    const base = d.G.filter(g => g.lo >= thr);
    const tiles = TRAITS.map(tr => {
      const rel = tr.rev ? set.filter(g => g.pos >= 0) : set;
      const s = traitShare(set, tr), b = traitShare(base, tr);
      return { k: tr.k, has: rel.length > 0, n: rel.length, small: rel.length > 0 && rel.length < SMALL, s, b, up: s - b > 0.05 };
    });
    const top = [...set].sort((a, b) => b.lo - a.lo || b.rev - a.rev).slice(0, 12);
    return { set, tiles, top, small: set.length > 0 && set.length < SMALL };
  });
  const traitLabel = $derived(`${genreLabel}${band === null ? ', all prices' : ', ' + BANDS[band].k}`);
</script>

<div class="bar">
  <ThresholdSelect />
  <label>Genre comparison
    <select id="dd-metric" bind:value={metric}><option value="share">reach rate (share meeting the threshold)</option><option value="mean">mean owner-band midpoint</option></select>
  </label>
  <div class="crumb">
    <button onclick={() => { $peerGenre = null; $peerBand = null; }}>All genres</button>
    {#if genre !== null}<span> › </span><b>{GEN[genre]}</b>{/if}
    {#if band !== null}<span> › </span><b>{BANDS[band].k}</b>{/if}
    {#if genre === null && band === null}<span style="color:var(--muted)">  (nothing selected)</span>{/if}
  </div>
  <CopyLink />
</div>
<p class="note scope-note">The threshold moves this tool, the explorer and the peer lab. The opening story is written at 100,000 owners and stays there. Your genre, shelf and threshold are also carried in the page address, so the link above reproduces this view.</p>
{#if !$dataset}<p class="loading">Loading {fmt($dataset?.meta?.N ?? 99754)} games…</p>{/if}
<div class="grid">
  <div class="panel">
    <h3>1 · Genre reach</h3>
    <p class="q">{metric === 'share' ? 'How often do games in each genre reach the threshold?' : 'How do mean owner-band midpoints differ across genres?'} <em>Click a bubble or its genre label to compare the shelves below.</em></p>
    <div class="tool-scroll"><svg bind:this={bubbleSvg} id="dd-bubbles" viewBox="0 0 1060 354" role="group" aria-label="Genre bubbles on a shared numeric axis"></svg></div>
    <p class="note">Compare bubble centres against the shared axis; area repeats the same value, not the number of games. The dashed line is the all-games baseline. Sample sizes appear below each genre; multi-genre games appear in each genre they carry. {metric === 'share' ? 'The axis and area scale stay fixed when you move the owner threshold. A hollow dot marks a zero rate.' : 'Midpoints are an approximation of owner bands; this mean can be pulled up by a few large games.'}</p>
  </div>
  <div class="panel">
    <h3>2 · Price shelves</h3>
    <p class="q" id="dd-q2">Within <em>{genreLabel}</em>, how often does a game on each shelf reach the threshold? <em>Click a shelf to list its traits.</em></p>
    <div class="tool-scroll"><svg bind:this={shelfSvg} id="dd-shelves" viewBox="0 0 1060 320" role="group" aria-label="Price shelves with fractional cells and shared 0 to 100 percent rulers"></svg></div>
    {#if best}
      <p class="note answer" aria-live="polite">Highest reach rate in <em>{genreLabel}</em> among shelves with at least {SMALL} games: <b>{best.k}</b> at {precisePct(best.share)} ({fmt(best.h)} of {fmt(best.n)}). A rate, not a recommendation: pricier shelves hold different teams and budgets.</p>
    {/if}
    <p class="note">One full cell = 5 percentage points; partial cells preserve the actual rate. Below each shelf, the dot shows that rate on the same 0–100% ruler; the vertical tick marks the rate for <em>{genreLabel}</em> across all prices. Counts show games reaching the threshold / all games on the shelf. * = fewer than {SMALL} games.</p>
  </div>
  <div class="panel">
    <h3>3 · Traits of the successful games</h3>
    {#if sets}
      <p class="q" id="dd-q3">What {sets.set.length === 1 ? 'does' : 'do'} the <em>{fmt(sets.set.length)} successful {sets.set.length === 1 ? 'game' : 'games'}</em> in <em>{traitLabel}</em> have in common?</p>
      {#if sets.small}
        <p class="sample-banner" role="status"><b>Small peer group.</b> These tiles come from {fmt(sets.set.length)} {sets.set.length === 1 ? 'game' : 'games'}, so a few titles can move a share by many points. Shares marked * rest on fewer than {SMALL} games. The peer lab below shows the uncertainty as an interval.</p>
      {:else if !sets.set.length}
        <p class="sample-banner" role="status">No successful games in this selection at this threshold. That is a count of zero, not a rate of zero: try a wider shelf or a lower threshold.</p>
      {/if}
      <div class="traits" id="dd-traits">
        {#each sets.tiles as t}
          <div class="trait" class:small={t.small}>
            <div class="n">{t.has ? pct(t.s) + (t.small ? ' *' : '') : '–'}</div>
            <div class="l">{t.k}</div>
            <div class="d" class:up={t.up}>{t.up ? '▲ ' : ''}all successful: {pct(t.b)}</div>
          </div>
        {/each}
      </div>
      <div class="tscroll">
        <table id="dd-table">
          {#if !sets.top.length}
            <tbody><tr><td class="empty">No successful games in this selection.</td></tr></tbody>
          {:else}
            <thead><tr><th>Game</th><th>Price</th><th>Owners ≥</th>{#each TRAITS as tr}<th>{tr.k}</th>{/each}</tr></thead>
            <tbody>
              {#each sets.top as g}
                <tr>
                  <td>{g.name || '(unnamed)'}</td>
                  <td class="mono">{g.price ? '$' + g.price.toFixed(2) : 'Free'}</td>
                  <td class="mono">{d3.format('.2~s')(g.lo)}</td>
                  {#each TRAITS as tr}<td class="c"><span class="box" class:on={tr.f(g)}></span></td>{/each}
                </tr>
              {/each}
            </tbody>
          {/if}
        </table>
      </div>
    {:else}
      <p class="q" id="dd-q3"></p>
    {/if}
    <p class="note">Each tile shows the share of successful games in the current selection that meet the condition, and below it the same share among all successful games. ▲ marks a share at least 5 points above that baseline; * marks a share from fewer than {SMALL} games. Filled box = meets condition. Review share needs ≥50 reviews. Owner estimates are bands, not sales.</p>
  </div>
</div>
