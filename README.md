# AquaSense Full Dashboard

## Existing Firebase configuration
- Project: `aquasensi-c36f5`
- Realtime Database: `https://aquasensi-c36f5-default-rtdb.firebaseio.com`
- Read path: `/AquaSense/telemetry`
- Live listener: Firebase Realtime Database `onValue()`
- Explicit REST API test on page load: `GET /AquaSense/telemetry.json`

## Deploy to Vercel
1. Upload the contents of this folder to GitHub.
2. Import the repository in Vercel.
3. Framework preset: Other.
4. Build command: leave blank.
5. Output directory: `public`.
6. Deploy.

## Local testing
Serve the `public` folder using a local server; don't double-click index.html:
`cd public` then `python -m http.server 8000`, open `http://localhost:8000`.

## Expected firmware keys
`ph`, `ph_voltage`, `ph_raw`, `water_temperature_c`, `water_temperature_sensor_ok`, `tds_raw`, `tds_voltage`, `turbidity_raw`, `turbidity_voltage`, `turbidity_level`, `turbidity_status`, `air_temperature_c`, `humidity_percent`, `dht_sensor_ok`, `wifi_rssi`, `device_ip`, `uptime_seconds`, `last_update_ms`.

TDS is shown as raw ADC, not ppm, because the current firmware payload has no calibrated ppm value.

## Important limitations
- The current firmware overwrites `/AquaSense/telemetry`; charts collect session points only while the page is open. Persistent history requires writing timestamped records to a separate Firebase history path.
- Predictions are simple linear trend estimates, not an ML model. The +5 minute estimate assumes the current ESP32 upload cadence of about five seconds (60 sample intervals).
- Alert bands are demonstration values: pH 6.5–8.5, water temperature 20–32°C and turbidity index >=7. Species-specific values may differ.
- Device enquiry button is a placeholder. Set `BUY_DEVICE_URL` in `public/app.js` to your official store or enquiry URL.
- This environment could not independently access the live Firebase endpoint during file creation. The browser will perform the actual REST API test on load; check its connection status and browser console.

## Firebase security
For a public dashboard, the telemetry node needs public read access. Example only—merge with existing rules:
`{ "rules": { "AquaSense": { "telemetry": { ".read": true, ".write": "auth != null" } } } }`
Do not set public writes. Because the ESP32 uses anonymous authentication, `auth != null` does not restrict writes to only your ESP32.
