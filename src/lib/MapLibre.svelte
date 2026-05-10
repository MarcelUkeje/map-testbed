<script>
  import { onMount } from 'svelte';
  import maplibregl from 'maplibre-gl';
  import 'maplibre-gl/dist/maplibre-gl.css';
  // Note: Install the free package via `npm install @geoman-io/maplibre-geoman-free`
  import { Geoman } from '@geoman-io/maplibre-geoman-free';
  import '@geoman-io/maplibre-geoman-free/dist/maplibre-geoman.css';

  let mapContainer;
  let map;

  onMount(() => {
    // 1. Initialize MapLibre
    map = new maplibregl.Map({
      container: mapContainer,
      style: 'https://basemaps.cartocdn.com/gl/positron-gl-style/style.json',
    //   style: 'https://demotiles.maplibre.org/style.json', // Replace with your vector tile source
      center: [7.0, 5.4], // Set to your default coordinates
      zoom: 12
    });

    map.on('load', () => {
      // 2. Initialize Geoman Free
      const geoman = new Geoman(map);
      
      // 3. Mount the standard drawing controls to the UI
      geoman.addControls({
        drawPolygon: true,
        drawMarker: false,   // Disable tools you don't need for geofencing
        drawCircle: false,
        drawPolyline: false,
        editMode: true,
        dragMode: true,
        removalMode: true,
      });

      // 4. Listen for the creation of a new geofence
      map.on('gm:create', (e) => {
        const geojson = e.layer.toGeoJSON();
        console.log('Geofence Coordinates Captured:', geojson);
        
        // TODO: Prompt admin for a Territory Name and push 'geojson' to your backend
      });
    });

    return () => {
      if (map) map.remove(); // Keep your Svelte components clean
    };
  });
</script>

<div bind:this={mapContainer} style="width: 100%; height: 600px; border-radius: 8px;"></div>