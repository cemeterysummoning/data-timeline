<!-- <script>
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
  style="border: 2px solid {color}"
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

    <h2>{event.year}: {event.title}</h2>

    <div class="description">
        <p>{event.description}</p>
    </div>

    <div class="card-footer">
        {#each event.source as source}
            <a href="/sources/#{source}">[{source}]</a>
        {/each}

    </div>

  </div>
</article>

<style>
  .card {
    width: 290px;
    box-sizing: border-box;
    background: #faf9f1;
    position: relative;
    /* z-index: 1; */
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
</style> -->


<script>
  let { event, color = '#006566' } = $props();
</script>

<article class="event-card" style={`--accent: ${color}`}>
  <div class="year-bubble">
    {event.year}
  </div>

  <div class="card-content">
    {#if event.subtitle}
      <div class="subtitle">{event.subtitle}</div>
    {/if}

    <h2>{event.year}: {event.title}</h2>

    <div class="description">
      <p>{event.description}</p>
    </div>

    <div class="card-footer">
      {#each event.source as source}
        <a href="/sources/#{source}">[{source}]</a>
      {/each}
    </div>
  </div>
</article>

<style>
  .event-card {
    position: relative;
    width: 54px;
    z-index: 1;
  }

  /* Year circle */
  .year-bubble {
    width: 54px;
    height: 54px;
    box-sizing: border-box;
    border: 2px solid var(--accent);
    border-radius: 50%;
    background: #faf9f1;

    display: flex;
    align-items: center;
    justify-content: center;

    color: var(--accent);
    font: bold 12px monospace;

    cursor: pointer;
    position: relative;
    z-index: 2;

    transition:
      background 0.2s ease,
      color 0.2s ease,
      transform 0.2s ease;
  }

  /* Hidden information card */
  .card-content {
    position: absolute;
    top: 50%;
    left: 50%;

    width: 270px;
    box-sizing: border-box;
    padding: 18px;

    background: #faf9f1;
    border: 2px solid var(--accent);
    box-shadow: 4px 4px 0 rgba(0, 0, 0, 0.12);

    opacity: 0;
    visibility: hidden;
    pointer-events: none;

    transform: translate(-50%, -48%) scale(0.96);
    transform-origin: center;

    transition:
      opacity 0.2s ease,
      transform 0.2s ease,
      visibility 0.2s;
    
    z-index: 10;
  }

  /* Reveal on hover */
  .event-card:hover {
    z-index: 100;
  }

  .event-card:hover .year-bubble {
    background: var(--accent);
    color: #faf9f1;
    transform: scale(1.12);
  }

  .event-card:hover .card-content {
    opacity: 1;
    visibility: visible;
    pointer-events: auto;
    transform: translate(-50%, -48%) scale(1);
  }

  .subtitle {
    font: 10px monospace;
    color: #77776c;
    text-transform: uppercase;
    margin-bottom: 8px;
  }

  h2 {
    font: 600 18px/1.35 Arial, sans-serif;
    color: #252720;
    margin: 0 0 12px;
  }

  .description {
    max-height: 100px;
    overflow-y: auto;
  }

  .description p {
    font: 12px/1.6 monospace;
    color: #64665c;
    margin: 0;
  }

  .card-footer {
    border-top: 1px solid #d5d2c5;
    padding-top: 10px;
    margin-top: 16px;
    font: 10px monospace;
  }

  .card-footer a {
    color: var(--accent);
    text-decoration: none;
  }

  .card-footer a:hover {
    text-decoration: underline;
  }

  /* Keyboard accessibility */
  .event-card:focus-within .card-content {
    opacity: 1;
    visibility: visible;
    pointer-events: auto;
    transform: translate(-50%, -48%) scale(1);
  }

  .event-card:focus-within .year-bubble {
    background: var(--accent);
    color: #faf9f1;
  }
</style>
