# HydroBloom

<p align="center">
  <img src="frontend/public/logo.png" alt="HydroBloom — Smart Watering Irrigation" width="320">
</p>

HydroBloom is a smart irrigation app paired with an ESP32-based garden
controller. It brings soil and environmental readings together with simple
automatic and manual watering controls in one dashboard.

## The app

The HydroBloom dashboard is available as an Android app and a browser-based
dashboard. It helps users:

- Monitor soil moisture, temperature, humidity, and device status.
- Enable automatic watering when soil moisture reaches the configured dry
  threshold.
- Start a timed 10-second manual watering cycle.
- Review notable reading changes and watering activity in **Recent Readings**.

Automatic watering is off when the controller starts. When enabled, it starts
watering at or below 35% soil moisture and stops at 45%, providing a buffer to
avoid rapid relay switching.

## How it works

The ESP32 reads two soil-moisture probes and a temperature/humidity sensor. It
sends readings through Google Forms to Google Sheets. The Express backend
provides the dashboard with the latest readings and queues control requests;
the ESP32 polls the backend to receive those requests.

```text
ESP32 sensors ──> Google Forms ──> Readings Sheet
      ▲                                  │
      │                                  ▼
      └── control requests <── Backend <── HydroBloom app
                                └────────── Browser dashboard
```

## License

This project is licensed under the Apache License 2.0. See [LICENSE](LICENSE).
