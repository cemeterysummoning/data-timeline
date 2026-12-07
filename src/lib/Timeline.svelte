<script>
    import technological from './technological.json';
    import social from './social.json';
    import legal from './legal.json';
    // @ts-ignore
    import Card from './Card.svelte';

    const categories = [
        {
        id: 'technological',
        name: 'Technological / hardware advancements',
        color: '#000080',
        events: technological,
        lane: 0
        },
        {
        id: 'social',
        name: 'Social attitudes toward data',
        color: '#006566',
        events: social,
        lane: 1
        },
        {
        id: 'political',
        name: 'Legal and Political developments',
        color: '#704C91',
        events: legal, 
        lane: 2
        }
    ];

    const startYear = 1840;
    const endYear = 2026;

    const cardWidth = 290;
    const edgePadding = cardWidth / 2 + 20;
    const timelineWidth = 4800;
    const contentWidth = timelineWidth - edgePadding * 2;
    // Timeline year -> horizontal pixel position
    // @ts-ignore
    function getX(year) {
    return (
        edgePadding +
        ((year - startYear) / (endYear - startYear)) *
        contentWidth
    );
    }

    const laneHeight = 225;
    // @ts-ignore

    // @ts-ignore
    let events = $derived(
        categories.flatMap(category =>
        // @ts-ignore
        category.events.map(event => ({
            ...event,
            category: category.id,
            categoryName: category.name,
            color: category.color,
            lane: category.lane
        }))
        )
    );

    // Vertical position determined by category
    // @ts-ignore
    function getY(event) {
        return event.lane * laneHeight;
    }
    const bubbleSize = 54;
</script>

<div class="timeline-scroll">
  <div class="timeline" style={`width: ${timelineWidth}px; height: ${categories.length * laneHeight}px`} >

    {#each categories as category}
      <div
        class="lane"
        style={`
          top: ${category.lane * laneHeight}px;
          --accent: ${category.color};
        `}
      >
        <div class="lane-label">
          {category.name}
        </div>
      </div>
    {/each}

    <div class="axis"></div>

    {#each [1840, 1850, 1860, 1870, 1880, 1890, 1900, 1910, 1920, 1930, 1940, 1950, 1960, 1970, 1980, 1990, 2000, 2010, 2020] as year}
      <div
        class="year-marker"
        style={`left: ${getX(year)}px`}
      >
        <span>{year}</span>
      </div>
    {/each}

{#each events as event, i (`${event.category}-${event.year}-${i}`)}
  <div
    class="event"
    style={`
    left: ${getX(event.year) - bubbleSize / 2}px;
    top: ${getY(event) + 132}px;
    --accent: ${event.color};
    --connector-height: ${getY(event) + 77}px;
  `}
  >
    <div class="connector"></div>
    <div class="marker"></div>

    <div class="event-card">
      <Card {event} color={event.color} />
    </div>
  </div>
{/each}

  </div>
</div>

<style>
  .timeline-scroll {
    width: 100%;
    overflow-x: auto;
    overflow-y: visible;
    padding-top: 20px;
    padding-bottom: 30px;
  }

  .timeline {
    position: relative;
    background: #f3f0df;
  }

  .lane {
    position: absolute;
    left: 0;
    width: 100%;
    height: 350px;
    box-sizing: border-box;
    /* border-bottom: 1px solid #d5d2c5; */
  }

  .lane-label {
    position: absolute;
    left: 10px;
    top: 65px;
    color: var(--accent);
    font: bold 12px monospace;
    text-transform: uppercase;
  }

  .axis {
    position: absolute;
    top: 55px;
    width: 100%;
    height: 2px;
    background: #252720;
  }

  .year-marker {
    position: absolute;
    top: 55px;
    transform: translateX(-50%);
    height: 15px;
    border-left: 1px solid #252720;
    z-index: 0;
  }

  .year-marker span {
    position: absolute;
    top: -25px;
    left: -15px;
    font-size: 13px;
    font-weight: bold;
  }

.event {
  position: absolute;
  width: 54px;
  z-index: 1;
}

.event:hover {
  z-index: 100;
}

/* Connector behind all cards */
.connector {
  position: absolute;
  top: calc(-1 * var(--connector-height));
  left: 50%;
  height: var(--connector-height);
  border-left: 1px solid var(--accent);
  z-index: 0;
}

/* Timeline marker */
.marker {
  position: absolute;
  top: calc(-1 * var(--connector-height) - 5px);
  left: 50%;
  width: 10px;
  height: 10px;
  transform: translateX(-50%);
  background: var(--accent);
  border: 1px solid #252720;
  z-index: 0;
}

/* Cards above connectors */
.event-card {
  position: relative;
  z-index: 1;
}

</style>