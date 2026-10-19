<script>
	import { onMount } from 'svelte';
	import * as d3 from 'd3';

	let data = $state([]);

	// Chart size and margins
	const width = 800;
	const height = 450;
	const margin = { top: 20, right: 30, bottom: 40, left: 70 };

	onMount(async () => {
		// d3.csv loads every value as a string, so convert each column to a number
		data = await d3.csv('/us_road_deaths_by_year.csv', (d) => ({
			year: +d.year,
			fatalities: +d.fatalities,
			vmt_billions: +d.vmt_billions,
			rate_per_100m_vmt: +d.rate_per_100m_vmt,
			population: +d.population
		}));
	});

	// Scales: year → x position, death count → y position (starts at 0)
	let x = $derived(
		d3
			.scaleLinear()
			.domain(d3.extent(data, (d) => d.year))
			.range([margin.left, width - margin.right])
	);
	let y = $derived(
		d3
			.scaleLinear()
			.domain([0, d3.max(data, (d) => d.fatalities) ?? 1])
			.nice()
			.range([height - margin.bottom, margin.top])
	);

	let linePath = $derived(
		d3
			.line()
			.x((d) => x(d.year))
			.y((d) => y(d.fatalities))(data)
	);
</script>

<h1>U.S. road deaths, 1975–2024</h1>
<p class="note">Number of people killed in fatal crashes per year (a count, not a rate).</p>

{#if data.length}
	<svg viewBox="0 0 {width} {height}" role="img" aria-label="Line chart of U.S. road deaths per year">
		<!-- y-axis gridlines + labels -->
		{#each y.ticks(6) as tick}
			<g transform="translate(0, {y(tick)})">
				<line class="grid" x1={margin.left} x2={width - margin.right} />
				<text class="tick" x={margin.left - 8} dy="0.32em" text-anchor="end">
					{d3.format(',')(tick)}
				</text>
			</g>
		{/each}

		<!-- x-axis baseline + labels -->
		<line
			class="axis"
			x1={margin.left}
			x2={width - margin.right}
			y1={height - margin.bottom}
			y2={height - margin.bottom}
		/>
		{#each x.ticks(10) as tick}
			<text class="tick" x={x(tick)} y={height - margin.bottom + 20} text-anchor="middle">
				{tick}
			</text>
		{/each}

		<!-- axis titles -->
		<text class="title" x={(margin.left + width - margin.right) / 2} y={height - 4} text-anchor="middle">
			Year
		</text>
		<text
			class="title"
			transform="translate(16, {(margin.top + height - margin.bottom) / 2}) rotate(-90)"
			text-anchor="middle"
		>
			Deaths
		</text>

		<!-- the line -->
		<path class="line" d={linePath} />
	</svg>
	<p class="note">Source: NHTSA FARS (Final values; 2024 is preliminary).</p>
{:else}
	<p>Loading…</p>
{/if}

<style>
	svg {
		width: 100%;
		max-width: 800px;
		height: auto;
		font-family: system-ui, sans-serif;
	}
	.line {
		fill: none;
		stroke: #2a6fdb;
		stroke-width: 2;
	}
	.grid {
		stroke: #e5e5e5;
	}
	.axis {
		stroke: #888;
	}
	.tick {
		font-size: 12px;
		fill: #555;
	}
	.title {
		font-size: 13px;
		fill: #333;
	}
	.note {
		color: #666;
		font-size: 14px;
	}
</style>
