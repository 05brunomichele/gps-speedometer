# GPS Speedometer & Trip Dashboard

A mobile-first web application designed for scooter or bike riders to track their trips in real-time. This app runs entirely in the browser using the device's GPS and stores all data locally.

### Key Features:

*   ** speedometer**: View your current speed in both a large digital format and a classic analog gauge.
*   **📊 Comprehensive Trip Stats**: Tracks current distance, trip duration, average speed, max speed, and current altitude.
*   **⛽ Fuel Management**:
    *   Estimates current fuel level and remaining range.
    *   Features an auto-calibrating consumption rate (km/L) based on refueling data.
    *   Allows manual setting and resetting of consumption values.
*   **🗺️ Route Mapping**: After stopping a trip, the traveled route is displayed on an interactive map using Leaflet.js.
*   **🔒 Data Persistence**: All key data (total distance, fuel level, consumption rate) is saved in the browser's `localStorage`, so it persists between sessions.
*   **📱 Mobile-Optimized**: Designed with a clean, compact interface suitable for phone screens, including a "Picture-in-Picture" style speed display.
