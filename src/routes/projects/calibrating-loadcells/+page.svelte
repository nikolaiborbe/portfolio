<script lang="ts">
	import { asset, resolve } from '$app/paths';

	const firstAttempt = asset('/projects/calibrating-loadcells/img-3264.jpg');
	const laterPhotos = [
		{
			src: asset('/projects/calibrating-loadcells/img-3447.jpg'),
			alt: 'A vertical calibration setup with a blue strap anchored to the floor'
		},
		{
			src: asset('/projects/calibrating-loadcells/img-3451.jpg'),
			alt: 'A wider view of the vertical setup beside the workshop door'
		},
		{
			src: asset('/projects/calibrating-loadcells/img-3450.jpg'),
			alt: 'Close-up of the metal eye bolts used as floor anchors'
		},
		{
			src: asset('/projects/calibrating-loadcells/img-3448.jpg'),
			alt: 'A digital scale hanging from a hook and attached to the blue strap'
		},
		{
			src: asset('/projects/calibrating-loadcells/img-3449.jpg'),
			alt: 'Close-up of the blue strap attached to a floor anchor'
		}
	];
</script>

<svelte:head>
	<title>Calibrating loadcells | Nikolai Borbe</title>
</svelte:head>

<nav><a href={resolve('/projects')}>← Projects</a></nav>

<article>
	<h1>Calibrating loadcells</h1>

	<h2>First attempt</h2>
	<p>
		<a href={firstAttempt}>
			<img src={firstAttempt} alt="Calibration setup with an orange band stretched horizontally" />
		</a>
	</p>

	<h2>Later attempts</h2>
	<p>These setups worked much better.</p>
	{#each laterPhotos as photo (photo.src)}
		<p>
			<a href={photo.src}><img src={photo.src} alt={photo.alt} loading="lazy" /></a>
		</p>
	{/each}
</article>

<style>
	img {
		max-width: min(100%, 720px);
		height: auto;
	}
</style>
