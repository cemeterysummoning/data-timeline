<script>
  let { event, color = '#006566' } = $props();

  // @ts-ignore
  import sources from './sources.json';

  // @ts-ignore
//   let eventSources = $derived(
//     (event.sources ?? [])
//       // @ts-ignore
//       .map(id => sources.find(source => source.id === id))
//       .filter(Boolean)
//   );
</script>

<article
  class="card"
  style={`--accent: ${color}`}
>
  {#if event.tag}
    <div class="card-tag">
      {event.tag}
    </div>
  {/if}

  <div class="card-content">

    {#if event.subtitle}
      <div class="subtitle">
        {event.subtitle}
      </div>
    {/if}

    <h2>{event.title}</h2>

    <div class="description">
        <p>{event.description}</p>
    </div>

    <div class="card-footer">
        {#each event.source as source}
            <a href="/sources/#{source}">[{source}]</a>
        {/each}

      <!-- {#if event.source}
        
        <a href="/sources/#{event.source}">{event.source}</a>
      {/if} -->
    </div>

  </div>
</article>

<style>
  .card {
    width: 290px;
    box-sizing: border-box;
    background: #faf9f1;
    border: 1px solid #252720;
  }

  .card-tag {
    padding: 9px;
    background: var(--accent);
    color: white;
    font: 11px monospace;
  }

  .card-content {
    padding: 14px;
  }

  h2 {
    font-size: 20px;
  }

  p {
    font: 12px/1.5 monospace;
    color: #64665c;
  }

  .card-footer {
    border-top: 1px solid #c5c3b7;
    padding-top: 12px;
    margin-top: 25px;
    font: 10px monospace;
  }

  .description {
    max-height: 30px;
    overflow: hidden;
    transition: max-height 0.35s ease;
  }
  

  .description p {
    font: 12px/1.5 monospace;
    color: #64665c;
    margin: 0;
  }

  .card:hover .description {
    max-height: 300px;
  }

  .card:hover {
    z-index: 100;
    box-shadow: 4px 4px 0 rgba(0, 0, 0, 0.15);
  }
</style>