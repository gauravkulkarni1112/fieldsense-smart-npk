FIELDSENSE SMART NPK WEBSITE

1. Extract this ZIP.
2. Open index.html in Chrome.
3. Open API Settings from the left navigation.
4. Paste your deployed Google Apps Script Web App URL ending in /exec.
5. Click Save & connect.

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
