<<script>
    import sources from '../../lib/sources.json';
    // Sources are listed in number order, matching the numbers on the cards.
    // @ts-ignore
    let sourcelist = [...sources].sort((a, b) => parseInt(a.id, 10) - parseInt(b.id, 10));
</script>
<h1>Sources</h1>
<br>
{#each sourcelist as source}
    <div id={source.id}><a href={source.url} target="_blank" rel="noopener">[{source.id}]</a>
        <p style="padding-left: 2em; overflow-wrap: anywhere">{source.citation}</p></div>
    <br>
{/each}
