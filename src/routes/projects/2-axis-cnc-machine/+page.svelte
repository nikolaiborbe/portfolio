<script lang="ts">
	import { asset, resolve } from '$app/paths';

	const video = asset('/projects/2-axis-cnc-machine/img-3463.mp4');
	const photos = [
		{
			src: asset('/projects/2-axis-cnc-machine/img-3429.jpg'),
			alt: 'A hand pointing at a component mounted on a metal rail'
		},
		{
			src: asset('/projects/2-axis-cnc-machine/img-3457.jpg'),
			alt: 'Two people in protective clothing standing beside a large cylinder'
		},
		{
			src: asset('/projects/2-axis-cnc-machine/img-3458.jpg'),
			alt: 'Close-up of the inside of a dark cylinder'
		},
		{
			src: asset('/projects/2-axis-cnc-machine/img-3235.jpg'),
			alt: 'Three wires connected to terminals on a metal housing'
		},
		{
			src: asset('/projects/2-axis-cnc-machine/img-3292.jpg'),
			alt: 'A wired mechanical assembly with a blue coupling'
		},
		{
			src: asset('/projects/2-axis-cnc-machine/img-3233.jpg'),
			alt: 'Wiring inside an open electrical enclosure'
		},
		{
			src: asset('/projects/2-axis-cnc-machine/img-3283.jpg'),
			alt: 'An open electrical control unit on a workbench'
		},
		{
			src: asset('/projects/2-axis-cnc-machine/img-3229.jpg'),
			alt: 'Close-up of a labeled terminal strip with colored wires'
		},
		{
			src: asset('/projects/2-axis-cnc-machine/img-3201.jpg'),
			alt: 'A round metal plate on a workshop floor'
		},
		{
			src: asset('/projects/2-axis-cnc-machine/img-3299.jpg'),
			alt: 'A hand holding a motor with a blue shaft coupling'
		}
	];
</script>

<svelte:head>
	<title>2-axis CNC machine | Nikolai Borbe</title>
</svelte:head>

<nav><a href={resolve('/projects')}>← Projects</a></nav>

<article>
	<h1>2-axis CNC machine</h1>

	<p>
		As part of Propulse (a student rocket team), we had to drill holes in the airframe of the
		rocket very precisely. Previous years' teams had built most of the machine, but this year we
		wanted to improve it a bit. I wrote the code, built all the electronics, fixed the motor
		drivers, and programmed the 3-phase shifter controlling the spindle motor.
	</p>
	<p>
		The drilling worked successfully. The control system ran an optimal pathfinding algorithm to
		make the drilling as efficient as possible, and the end result was holes whose precision we
		couldn't measure because we didn't have access to precise enough measurement equipment.
	</p>
	<p>
		There are a bunch of things I would change. There were some small bugs: if the drill was reset
		in the wrong position, it could push it back in. Also, a setup sequence for calibration would
		have saved a lot of time.
	</p>

	<p><video src={video} controls playsinline preload="none"></video></p>
	<p><a href="https://www.instagram.com/p/DZu0dEvh4FO/">Watch on Instagram</a></p>

	{#each photos as photo (photo.src)}
		<p>
			<a href={photo.src}><img src={photo.src} alt={photo.alt} loading="lazy" /></a>
		</p>
	{/each}
</article>

<style>
	img,
	video {
		width: auto;
		max-width: min(100%, 720px);
		height: auto;
	}
</style>
