FIELDSENSE SMART NPK WEBSITE

1. Open the public GitHub Pages URL (or index.html over an HTTP server) in any browser.
2. The dashboard automatically connects to the configured public Google Apps Script API and refreshes every 30 seconds.
3. Use API Settings only if you want to test a different Apps Script Web App URL or adjust the refresh interval.

Expected API JSON format:
{
  "success": true,
  "data": [
    {
      "timestamp": "2026-12-06T14:45:49+05:30",
      "Nitrozen": 10,
      "phosphours": 14,
      "potassium": 28,
      "Tem (C)": 27.9,
      "Humidity (%)": 54.9,
      "Pressure (hPa)": 937.4,
      "Moisture (%)": 41,
      "Pump status": "OFF",
      "Voltage (V)": 6.27,
      "Current (mA)": 62.8,
      "Power (mW)": 394,
      "Latitude": 18.4564,
      "Longitude": 73.8773
    }
  ]
}

The dashboard is read-only: it displays pump status but does not control the pump.
If the Apps Script API is public, its returned data may be visible to anyone with the URL.
Chart.js and Leaflet/OpenStreetMap are loaded online, so internet access is required.
