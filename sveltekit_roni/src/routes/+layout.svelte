<script lang="ts">
	import '../app.css';
	import Footer from '$lib/components/Footer.svelte';

	let { children } = $props();
</script>

<svelte:head>
	<title>Roni | Front-End Developer &amp; Creative Coder</title>
	<meta
		name="description"
		content="Roni is a front-end developer building intuitive, purposeful web experiences with React, Svelte, and thoughtful motion."
	/>
	<meta property="og:title" content="Roni | Front-End Developer" />
	<meta
		property="og:description"
		content="Intuitive, purposeful web experiences built with React, Svelte, and thoughtful motion."
	/>
	<meta property="og:type" content="website" />
	<meta name="twitter:card" content="summary" />
	<meta name="twitter:title" content="Roni | Front-End Developer" />
	<meta
		name="twitter:description"
		content="Intuitive, purposeful web experiences built with React, Svelte, and thoughtful motion."
	/>
</svelte:head>

{@render children()}
<Footer />
