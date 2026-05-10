<script>
  import { onMount } from 'svelte';
  import 'leaflet/dist/leaflet.css';
  import '@geoman-io/leaflet-geoman-free/dist/leaflet-geoman.css';
  import L from 'leaflet';
  import '@geoman-io/leaflet-geoman-free';

  let mapContainer;

  onMount(() => {
    const map = L.map(mapContainer).setView([4.8156, 7.0498], 13); 

    // The Base Satellite Layer
    L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}', {
      attribution: 'Tiles &copy; Esri',
      maxZoom: 19
    }).addTo(map);

    // The Street Labels Overlay
    L.tileLayer('https://{s}.basemaps.cartocdn.com/rastertiles/voyager_only_labels/{z}/{x}/{y}{r}.png', {
      attribution: '&copy; CartoDB',
      maxZoom: 19,
      pane: 'shadowPane' // Keeps labels under the drawing tools but over the map
    }).addTo(map);

    map.pm.addControls({
      position: 'topleft',
      drawCircle: false,
      drawMarker: false,
      drawPolyline: false,
    });

    map.on('pm:create', (e) => {
      // console.log('Geoman Output:', e.layer.toGeoJSON());
      console.log('Geoman Output:', e.layer['toGeoJSON']());
    });

    return () => map.remove();
  });
</script>

<div bind:this={mapContainer} style="height: 100%; width: 100%;"></div>