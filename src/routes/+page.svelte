<script>
	import { onMount } from 'svelte';
	import { fade } from 'svelte/transition';
	import * as d3 from 'd3';
	import { asset } from '$app/paths';

	// ---------------------------------------------------------------------------
	// State: data from the CSV, and the ONE piece of story state — the active step.
	// ---------------------------------------------------------------------------
	let data = $state([]);
	let step = $state(0);

	// Chart geometry
	const width = 760;
	const height = 480;
	const margin = { top: 24, right: 160, bottom: 44, left: 76 };

	// The measures the story can plot
	const series = {
		fatalities: { label: 'Total deaths', color: '#5b6b7f', value: (d) => d.fatalities },
		population: { label: 'Population', color: '#2f8f5b', value: (d) => d.population },
		per100k: {
			label: 'Deaths / 100k people',
			color: '#2a6fdb',
			value: (d) => (d.fatalities / d.population) * 100000
		},
		rateVmt: { label: 'Deaths / 100M miles', color: '#d9822b', value: (d) => d.rate_per_100m_vmt },
		vmt: { label: 'Miles driven', color: '#7a5bb5', value: (d) => d.vmt_billions }
	};

	const fmtCount = d3.format(',');
	const fmtPop = (v) => (v === 0 ? '0' : d3.format('.3~s')(v).replace('G', 'B'));
	const fmtIndex = (v) => String(v);

	// ---------------------------------------------------------------------------
	// Scenes. Each step changes exactly ONE thing about the graphic.
	// Every number in the text is checked against us_road_deaths_by_year.csv.
	// ---------------------------------------------------------------------------
	const scenes = [
		{
			// 0 — the count
			title: 'Road deaths per year (count)',
			axis: 'Deaths',
			series: ['fatalities'],
			mode: 'raw',
			format: fmtCount,
			html: `<p>In 2024, <span class="hl">39,254 people</span> died on U.S. roads (a preliminary figure).</p>
			       <p>Across the 50 years shown here, the yearly <span class="hl">count</span> of deaths ranged from
			       32,479 (2011) to 51,093 (1979). It never fell below 32,000 in any year.</p>
			       <p>That is a serious, persistent toll.</p>`
		},
		{
			// 1 — swap measure: population
			title: 'U.S. resident population',
			axis: 'People',
			series: ['population'],
			mode: 'raw',
			format: fmtPop,
			html: `<p>Over the same years, the country grew. The U.S. population went from about
			       <span class="hl">216 million</span> in 1975 to about <span class="hl">340 million</span> in 2024,
			       roughly 57% more people.</p>
			       <p class="fine">The population series stitches together several Census releases, so it has
			       small seams (e.g. 1999→2000). It is fine for a per-person comparison.</p>`
		},
		{
			// 2 — swap measure: deaths per capita (the aha)
			title: 'Road deaths per 100,000 people (rate)',
			axis: 'Deaths per 100,000 people',
			series: ['per100k'],
			mode: 'raw',
			format: d3.format('~f'),
			html: `<p>Now divide deaths by population. In 1975 about <span class="hl">20.6</span> people died
			       per 100,000 residents; in 2024 it was about <span class="hl">11.5</span>, roughly 44% lower.</p>
			       <p>The drop isn't a straight line, though: the per-person rate hit its low of 10.3 in 2014,
			       then rose to 13.0 in 2021 before easing again.</p>`
		},
		{
			// 3 — swap axis: same line, re-expressed relative to 1975
			title: 'Deaths per 100,000 people, as % of the 1975 level',
			axis: 'Index (1975 = 100)',
			series: ['per100k'],
			mode: 'index',
			format: fmtIndex,
			html: `<p>To compare it with a different rate, let's re-express the same line relative to
			       its starting point: <span class="hl">1975 = 100</span>.</p>
			       <p>Same data, new axis. By 2024 the per-person rate sits at <span class="hl">56</span>.</p>`
		},
		{
			// 4 — add a line: deaths per 100M VMT
			title: 'Two rates, as % of their 1975 levels',
			axis: 'Index (1975 = 100)',
			series: ['per100k', 'rateVmt'],
			mode: 'index',
			format: fmtIndex,
			html: `<p>The official federal fatality rate, <span class="hl">deaths per 100 million vehicle miles
			       traveled (VMT)</span>, follows a similar shape: from 3.35 in 1975 to 1.19 in 2024,
			       or <span class="hl">36</span> on this scale.</p>
			       <p>It falls further than the per-person rate because Americans drove more: total miles
			       grew about 2.5× (1.33 → 3.29 trillion), while population grew about 1.6×.</p>`
		},
		{
			// 5 — highlight a year: 2020
			title: 'Two rates, as % of their 1975 levels',
			axis: 'Index (1975 = 100)',
			series: ['per100k', 'rateVmt'],
			mode: 'index',
			format: fmtIndex,
			highlight: 2020,
			html: `<p><span class="hl">2020 breaks the pattern.</span> Deaths per 100 million miles (orange)
			       jumped from 1.11 to 1.34, the largest one-year rise in this 50-year series.</p>
			       <p>Deaths per 100,000 people rose too, from 11.1 to 11.8.</p>`
		},
		{
			// 6 — swap measure: miles driven, 2020 still highlighted
			title: 'Vehicle miles traveled per year (billions of miles)',
			axis: 'Vehicle miles (billions)',
			series: ['vmt'],
			mode: 'raw',
			format: fmtCount,
			highlight: 2020,
			html: `<p>Here is the denominator of that per-mile rate: how much Americans drove.
			       In 2020, miles driven <span class="hl">fell about 11%</span> (3,262 → 2,904 billion).</p>
			       <p>Yet deaths <em>rose</em> about 7% (36,355 → 39,007). Fewer miles and more deaths
			       means more deaths per mile. This data shows that it happened; it doesn't say why.</p>`
		},
		{
			// 7 — swap back to the index view, now with the raw count alongside both rates
			title: 'Two rates and the count, as % of their 1975 levels',
			axis: 'Index (1975 = 100)',
			series: ['per100k', 'rateVmt', 'fatalities'],
			mode: 'index',
			format: fmtIndex,
			highlight: 2020,
			html: `<p>So why are many planners wary of deaths per VMT? Because it uses <em>driving</em>
			       as the yardstick. More miles make the denominator bigger, so the rate can fall even
			       when the number of people killed barely moves.</p>
			       <p>Here is the raw <span class="hl">count</span> on the same scale. In 2024 it sits at
			       <span class="hl">88</span>, about 12% below 1975, while the per-mile rate sits at 36.
			       Measured per mile, roads look far safer; measured in lives, the drop is much smaller.</p>
			       <p>A per-mile rate also can't give credit for something that saves lives by reducing
			       how much people need to drive.</p>`
		}
	];

	// ---------------------------------------------------------------------------
	// Everything the graphic shows is derived from `step`.
	// ---------------------------------------------------------------------------
	let scene = $derived(scenes[step]);

	function yValue(d, key) {
		const v = series[key].value(d);
		return scene.mode === 'index' ? (v / series[key].value(data[0])) * 100 : v;
	}

	let x = $derived(
		d3
			.scaleLinear()
			.domain(d3.extent(data, (d) => d.year))
			.range([margin.left, width - margin.right])
	);

	let y = $derived.by(() => {
		// Index scenes share one fixed domain so the axis doesn't move between them
		const max =
			scene.mode === 'index'
				? 120
				: (d3.max(scene.series, (k) => d3.max(data, (d) => series[k].value(d))) ?? 1);
		const s = d3.scaleLinear().domain([0, max]).range([height - margin.bottom, margin.top]);
		return scene.mode === 'index' ? s : s.nice();
	});

	let lines = $derived(
		scene.series.map((key) => {
			const last = data[data.length - 1];
			const hi = scene.highlight ? data.find((d) => d.year === scene.highlight) : null;
			return {
				key,
				...series[key],
				d: d3
					.line()
					.x((d) => x(d.year))
					.y((d) => y(yValue(d, key)))(data),
				labelY: y(yValue(last, key)),
				hiY: hi ? y(yValue(hi, key)) : null
			};
		})
	);

	// ---------------------------------------------------------------------------
	// Load data + set up scrollama (browser-only) in onMount
	// ---------------------------------------------------------------------------
	onMount(() => {
		let scroller;
		let cancelled = false;

		// d3.csv reads every value as a string — convert each column to a number
		// asset() adds the GitHub Pages base path in production
		d3.csv(asset('/us_road_deaths_by_year.csv'), (d) => ({
			year: +d.year,
			fatalities: +d.fatalities,
			vmt_billions: +d.vmt_billions,
			rate_per_100m_vmt: +d.rate_per_100m_vmt,
			population: +d.population
		})).then((rows) => {
			data = rows.sort((a, b) => a.year - b.year);
		});

		import('scrollama').then(({ default: scrollama }) => {
			if (cancelled) return;
			scroller = scrollama();
			scroller
				.setup({ step: '.step', offset: 0.6 })
				.onStepEnter(({ index }) => (step = index));
		});

		const onResize = () => scroller?.resize();
		window.addEventListener('resize', onResize);

		return () => {
			cancelled = true;
			window.removeEventListener('resize', onResize);
			scroller?.destroy();
		};
	});
</script>

<svelte:head>
	<title>How We Count Traffic Fatalities</title>
	<meta
		name="description"
		content="A scroll story about U.S. road deaths, 1975–2024, and why the way we measure them matters."
	/>
</svelte:head>

<header class="intro">
	<h1>Fifty years on America's roads</h1>
	<p class="dek">How you count road deaths changes the story they tell.</p>
	<a class="scroll-cue" href="#story" aria-label="Scroll down to start the story">
		<span>Scroll</span>
		<svg viewBox="0 0 24 24" width="28" height="28" aria-hidden="true">
			<path d="M6 9l6 6 6-6" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" />
		</svg>
	</a>
</header>

<section class="scrolly" id="story">
	<div class="graphic">
		<div class="chart">
			<h2 class="chart-title">{scene.title}</h2>
			{#if data.length}
				<svg viewBox="0 0 {width} {height}" role="img" aria-label={scene.title}>
					<!-- y gridlines + labels -->
					{#each y.ticks(6) as tick (tick)}
						<g transform="translate(0, {y(tick)})">
							<line class="grid" x1={margin.left} x2={width - margin.right} />
							<text class="tick" x={margin.left - 8} dy="0.32em" text-anchor="end">
								{scene.format(tick)}
							</text>
						</g>
					{/each}

					<!-- x baseline + labels -->
					<line
						class="axis"
						x1={margin.left}
						x2={width - margin.right}
						y1={height - margin.bottom}
						y2={height - margin.bottom}
					/>
					{#each x.ticks(10) as tick (tick)}
						<text class="tick" x={x(tick)} y={height - margin.bottom + 20} text-anchor="middle">
							{tick}
						</text>
					{/each}

					<!-- axis titles -->
					<text
						class="axis-title"
						x={(margin.left + width - margin.right) / 2}
						y={height - 6}
						text-anchor="middle">Year</text
					>
					<text
						class="axis-title"
						transform="translate(18, {(margin.top + height - margin.bottom) / 2}) rotate(-90)"
						text-anchor="middle">{scene.axis}</text
					>

					<!-- 2020 highlight -->
					{#if scene.highlight}
						<g transition:fade={{ duration: 300 }}>
							<line
								class="hi-rule"
								x1={x(scene.highlight)}
								x2={x(scene.highlight)}
								y1={margin.top}
								y2={height - margin.bottom}
							/>
							<text class="hi-label" x={x(scene.highlight)} y={margin.top - 6} text-anchor="middle">
								{scene.highlight}
							</text>
						</g>
					{/if}

					<!-- lines, keyed so a line persists (and animates) across scenes -->
					{#each lines as line (line.key)}
						<g in:fade={{ duration: 400 }}>
							<path class="line" d={line.d} style="stroke: {line.color}" />
							<text
								class="line-label"
								x={width - margin.right + 8}
								y={line.labelY}
								dy="0.32em"
								style="fill: {line.color}">{line.label}</text
							>
							{#if line.hiY !== null}
								<circle
									cx={x(scene.highlight)}
									cy={line.hiY}
									r="5"
									style="fill: {line.color}"
								/>
							{/if}
						</g>
					{/each}
				</svg>
			{:else}
				<p class="loading">Loading data…</p>
			{/if}
		</div>
	</div>

	<div class="steps">
		{#each scenes as s, i}
			<div class="step" class:active={i === step}>
				<div class="card">{@html s.html}</div>
			</div>
		{/each}
	</div>
</section>

<section class="outro">
	<h2>Count lives, not just miles</h2>
	<p>
		How we measure road deaths decides whether we see progress or a problem. Deaths per mile driven
		makes the roads look far safer every time we drive more. The measures that track what we actually
		care about are the <span class="hl">number of people killed</span> and the
		<span class="hl">deaths per person</span>, and both should sit next to any per-mile figure.
	</p>
	<p>
		By those measures, the trend has turned the wrong way. After reaching its low in 2014, the
		per-person death rate climbed to <span class="hl">13.0 per 100,000 in 2021</span>. Deaths have
		eased since that peak, but the preliminary 2024 count of <span class="hl">39,254</span> is still
		about <span class="hl">20% higher than in 2014</span>.
	</p>
	<p>
		These deaths are not inevitable. Ask your city and state to set safety goals in lives saved,
		not miles driven, and to back the street designs, speed limits and transportation choices that
		get everyone home safely.
	</p>
</section>

<footer class="notes">
	<h3>About the data</h3>
	<ul>
		<li>
			Deaths: NHTSA Fatality Analysis Reporting System (FARS), a census of fatal crashes. This
			counts deaths only; it says nothing about total crashes or injuries.
		</li>
		<li>
			Figures are FARS Final values (e.g. 2020 = 39,007; 2022 = 42,721; 2023 = 41,025), which differ
			slightly from widely reported early headlines. 2024 (39,254) is preliminary.
		</li>
		<li>Vehicle miles traveled: Federal Highway Administration. Population: U.S. Census.</li>
	</ul>
</footer>

<style>
	:global(body) {
		margin: 0;
		font-family: system-ui, -apple-system, 'Segoe UI', sans-serif;
		color: #1d2330;
		background: #fafaf8;
	}

	:global(:root) {
		--accent: #c0392b;
		--highlight: rgba(255, 213, 0, 0.45);
	}

	/* Title page fills the whole screen, so nothing from the chart peeks in below it */
	.intro {
		position: relative;
		box-sizing: border-box;
		min-height: 100vh;
		min-height: 100svh;
		display: flex;
		flex-direction: column;
		justify-content: center;
		align-items: center;
		text-align: center;
		padding: 0 16px 10vh;
	}
	.intro h1 {
		white-space: nowrap;
		font-size: clamp(1.2rem, 5.5vw, 3.4rem);
		margin: 0 0 0.75rem;
	}
	.dek {
		font-size: clamp(1rem, 2.5vw, 1.25rem);
		color: #555;
		margin: 0;
	}
	.scroll-cue {
		position: absolute;
		bottom: 28px;
		left: 50%;
		transform: translateX(-50%);
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 6px;
		color: #1d2330;
		text-decoration: none;
		font-size: 0.8rem;
		letter-spacing: 0.08em;
		text-transform: uppercase;
	}
	.scroll-cue span {
		background-image: linear-gradient(to bottom, transparent 25%, var(--highlight) 25%);
		padding: 0 0.2em;
	}
	.scroll-cue svg {
		box-sizing: content-box;
		padding: 6px;
		border-radius: 50%;
		background: var(--highlight);
		animation: bob 1.6s ease-in-out infinite;
	}
	@keyframes bob {
		0%,
		100% {
			transform: translateY(0);
		}
		50% {
			transform: translateY(6px);
		}
	}
	@media (prefers-reduced-motion: reduce) {
		.scroll-cue svg {
			animation: none;
		}
	}

	/* Key words: highlighter-pen effect covering the bottom 75% of the text */
	:global(.hl) {
		font-weight: inherit;
		background-image: linear-gradient(
			to bottom,
			transparent 25%,
			var(--highlight) 25%
		);
		padding: 0 0.15em;
		margin: 0 -0.05em;
		-webkit-box-decoration-break: clone;
		box-decoration-break: clone;
	}

	.outro {
		max-width: 720px;
		margin: 0 auto;
		padding: 10vh 16px 2rem;
		font-size: 1.1rem;
		line-height: 1.6;
	}
	.outro h2 {
		font-size: clamp(1.5rem, 3.5vw, 2.2rem);
		margin: 0 0 1rem;
	}
	.outro p {
		margin: 0 0 1rem;
	}

	/* Desktop: text column on the left, sticky chart on the right */
	.scrolly {
		display: grid;
		grid-template-columns: minmax(0, 2fr) minmax(0, 3fr);
		grid-template-areas: 'steps graphic';
		gap: 2rem;
		max-width: 1240px;
		margin: 0 auto;
		padding: 0 16px;
	}
	.graphic {
		grid-area: graphic;
		position: sticky;
		top: 0;
		height: 100vh;
		display: flex;
		align-items: center;
	}
	.chart {
		width: 100%;
	}
	.chart-title {
		font-size: 1.05rem;
		font-weight: 600;
		margin: 0 0 0.5rem;
	}
	.steps {
		grid-area: steps;
		padding-bottom: 40vh;
	}
	.step {
		min-height: 90vh;
		display: flex;
		align-items: center;
	}
	.card {
		background: #fff;
		border: 1px solid #e3e3e0;
		border-radius: 8px;
		padding: 1.25rem 1.5rem;
		line-height: 1.55;
		opacity: 0.35;
		transition: opacity 300ms;
	}
	.step.active .card {
		opacity: 1;
	}
	.card :global(p) {
		margin: 0 0 0.75rem;
	}
	.card :global(p:last-child) {
		margin-bottom: 0;
	}
	.card :global(.fine) {
		font-size: 0.85rem;
		color: #666;
	}

	svg {
		width: 100%;
		height: auto;
		max-height: 80vh;
	}
	.line {
		fill: none;
		stroke-width: 2.5;
		transition: d 700ms ease;
	}
	.grid {
		stroke: #e6e6e3;
	}
	.axis {
		stroke: #888;
	}
	.tick {
		font-size: 12px;
		fill: #666;
	}
	.axis-title {
		font-size: 13px;
		fill: #333;
	}
	.line-label {
		font-size: 13px;
		font-weight: 600;
	}
	.hi-rule {
		stroke: var(--accent);
		stroke-dasharray: 4 4;
	}
	.hi-label {
		font-size: 13px;
		font-weight: 700;
		fill: var(--accent);
	}
	.loading {
		color: #666;
	}

	.notes {
		max-width: 720px;
		margin: 0 auto;
		padding: 2rem 16px 4rem;
		font-size: 0.9rem;
		color: #555;
	}

	/* Mobile: chart sticks to the top, cards scroll over the lower half */
	@media (max-width: 800px) {
		.scrolly {
			grid-template-columns: 1fr;
			grid-template-areas: 'graphic' 'steps';
		}
		.graphic {
			grid-area: 1 / 1;
			height: 60vh;
			z-index: 0;
		}
		.steps {
			grid-area: 1 / 1;
			z-index: 1;
			padding-top: 60vh;
		}
		.card {
			background: rgba(255, 255, 255, 0.95);
		}
		.step.active .card {
			opacity: 1;
		}
	}
</style>
