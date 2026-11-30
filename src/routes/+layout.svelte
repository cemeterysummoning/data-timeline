<script>
	import './layout.css';
	import '../app.css';
	import favicon from '#lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<div id="main-box">
    <div class="desktop-header">
        <div class="desktop-title">browser.exe</div>
        <div class="flex mb-2">
            <p class="pr-12 pl-4"><a href="/">File</a></p>
            <p class="pr-12"><a href="/timeline">Explore</a></p>
            <p class="pr-12"><a href="/sources">Sources</a></p>
            <p class="pr-12"><a href="/about">About</a></p>
        </div>
        <div class="flex pl-4 pr-4">
            <p>Address</p>
            <div id="search-bar" class="pl-2">https://data.com/history</div>
        </div>
    </div>
    <div class="desktop">
		{@render children()}
    </div>
</div>
