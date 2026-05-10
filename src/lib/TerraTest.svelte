<script>
  import { onMount } from 'svelte';
  import 'leaflet/dist/leaflet.css';
  import L from 'leaflet';
  import { TerraDraw, TerraDrawPolygonMode } from 'terra-draw';
  import { TerraDrawLeafletAdapter } from 'terra-draw-leaflet-adapter';

  let mapContainer;

  onMount(() => {
    const map = L.map(mapContainer).setView([4.8156, 7.0498], 13)
    L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/World_Street_Map/MapServer/tile/{z}/{y}/{x}', {
      maxZoom: 19
    }).addTo(map);

    const draw = new TerraDraw({
      adapter: new TerraDrawLeafletAdapter({ lib: L, map }),
      modes: [new TerraDrawPolygonMode()]
    });

    draw.start();
    draw.setMode('polygon');

    draw.on('change', () => {
       const snapshot = draw.getSnapshot();
       console.log('Terra Draw Output:', snapshot);
    });

    return () => {
      draw.stop();
      map.remove();
    };
  });
</script>

<div bind:this={mapContainer} style="height: 100%; width: 100%;"></div>