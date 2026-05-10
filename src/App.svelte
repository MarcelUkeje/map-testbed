<script>
  import LeafletTest from './lib/LeafletTest.svelte';
  import MapboxTest from './lib/MapboxTest.svelte';
  import TerraTest from './lib/TerraTest.svelte';

  let activeMap = 'leaflet'; // Default view
</script>

<main>
  <div class="controls">
    <button on:click={() => activeMap = 'leaflet'}>Leaflet + Geoman</button>
    <button on:click={() => activeMap = 'mapbox'}>MapLibre + GL Draw</button>
    <button on:click={() => activeMap = 'terra'}>Terra Draw</button>
  </div>

  <div class="map-container">
    {#if activeMap === 'leaflet'}
      <LeafletTest />
    {:else if activeMap === 'mapbox'}
      <MapboxTest />
    {:else if activeMap === 'terra'}
      <TerraTest />
    {/if}
  </div>
</main>

<style>
  .controls { margin-bottom: 1rem; display: flex; gap: 10px; }
  .map-container { height: 80vh; width: 100%; border: 2px solid #ccc; }
</style>