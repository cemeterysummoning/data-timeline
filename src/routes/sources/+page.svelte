<script>
    import sources from '../../lib/sources.json';
    // @ts-ignore
    let sourcelist = sources.map(s => ({
        id: s.id,
        url: s.url,
        citation: s.citation
    // @ts-ignore
    //})).sort((a, b) => a.citation.localeCompare(b.citation));
    })).sort((a, b) => parseInt(a.id, 10) - parseInt(b.id, 10));
</script>
<h1>Sources</h1>
<br>
{#each sourcelist as source}
    <div id={source.id}><a href={source.url} id="source-link">[{source.id}]</a> 
        <p style="padding-left: 2em">{source.citation}</p></div>
    <br>
{/each}
