<script lang="ts">
	import katex from 'katex';
	import 'katex/dist/katex.min.css';

	let { tex, display = false }: { tex: string; display?: boolean } = $props();

	const markup = $derived(
		katex.renderToString(tex, {
			displayMode: display,
			throwOnError: false,
			trust: false,
			output: 'htmlAndMathml'
		})
	);
</script>

<!-- KaTeX generates this HTML with trust disabled; raw TeX is never inserted directly. -->
<!-- eslint-disable svelte/no-at-html-tags -->
{#if display}
	<div class="math-block">{@html markup}</div>
{:else}
	<span>{@html markup}</span>
{/if}

<!-- eslint-enable svelte/no-at-html-tags -->

<style>
	.math-block {
		max-width: 100%;
		overflow-x: auto;
		overflow-y: hidden;
		scrollbar-width: none;
		margin-block: 1rem;
		padding-block: 0.5rem;
	}

	.math-block::-webkit-scrollbar {
		display: none;
	}

	.math-block :global(.katex-display) {
		width: max-content;
		min-width: 100%;
		margin: 0;
		padding-block: 0.25rem;
	}
</style>
