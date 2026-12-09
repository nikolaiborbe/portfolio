<script lang="ts">
	const prefetched = new Set<string>();

	function prefetch(href: string) {
		if (prefetched.has(href)) return;
		prefetched.add(href);
		const link = document.createElement('link');
		link.rel = 'prefetch';
		link.href = href;
		document.head.appendChild(link);
	}
</script>

<h1>Exams</h1>

<h3>TMT4110 - Kjemi med laboratoriekurs</h3>
<div>
	<!-- svelte-ignore a11y_no_noninteractive_element_interactions -->
	<ul onmouseover={(e) => {
		const anchor = (e.target as HTMLElement).closest('a');
		if (anchor?.href) prefetch(anchor.href);
	}}>
		<li>
			<a href="/exams/Eks_2023_V_TMT4106_TMT4110_LF.pdf" target="_blank">Eksamen 2023 Vår (med løsningsforslag)</a>
		</li>
		<li>
			<a href="/exams/Eksamen kont 2024.pdf" target="_blank">Eksamen kont 2024</a>
		</li>
		<li>
			<a href="/exams/Eksamen kont med LF.pdf" target="_blank">Eksamen kont (med løsningsforslag)</a>
		</li>
		<li>
			<a href="/exams/Eksamen_TMT4101_4106_4110_V_2025 m_LF_SV.pdf" target="_blank">Eksamen 2025 Vår (med løsningsforslag)</a>
		</li>
	</ul>
</div>
