<script lang="ts">
	import { resolve } from '$app/paths';
</script>

<svelte:head>
	<title>Projects | Nikolai Borbe</title>
</svelte:head>

<nav><a href={resolve('/')}>← Home</a></nav>
<h1>Projects</h1>

<ul>
	<li><a href={resolve('/projects/2-axis-cnc-machine')}>2-axis CNC machine</a></li>
	<li><a href={resolve('/projects/calibrating-loadcells')}>Calibrating loadcells</a></li>
</ul>
