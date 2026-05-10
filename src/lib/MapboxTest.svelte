<script>
  import { onMount } from 'svelte';
  import 'maplibre-gl/dist/maplibre-gl.css';
  import '@mapbox/mapbox-gl-draw/dist/mapbox-gl-draw.css';
  import maplibregl from 'maplibre-gl';
  import MapboxDraw from '@mapbox/mapbox-gl-draw';

  let mapContainer;

  onMount(() => {
    const map = new maplibregl.Map({
      container: mapContainer,
      style: 'https://basemaps.cartocdn.com/gl/voyager-gl-style/style.json', // Real street data
      center: [7.0498, 4.8156],
      zoom: 14 // Zoomed in closer
    });

    const draw = new MapboxDraw({
      displayControlsDefault: false,
      controls: {
        polygon: true,
        trash: true
      }
    });

    map.addControl(draw);

    map.on('draw.create', (e) => {
      console.log('GL Draw Output:', e.features[0]);
    });

    return () => map.remove();
  });
</script>

<div bind:this={mapContainer} style="height: 100%; width: 100%;"></div>