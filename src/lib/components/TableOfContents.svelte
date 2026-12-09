<script lang="ts">
	type Section = { id: string; title: string };
	let { sections }: { sections: Section[] } = $props();
</script>

<nav aria-label="Table of contents">
	<p>Contents</p>
	<ul>
		{#each sections as section (section.id)}
			<li><a href="#{section.id}">{section.title}</a></li>
		{/each}
	</ul>
</nav>

<style>
	@media print {
		nav {
			display: none;
		}
	}
</style>
