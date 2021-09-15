# Winessense Backend

Production backend for **Winessense**, an EU-funded agricultural IoT platform that monitors vineyards across Europe in real time.

> **Note:** Source code is proprietary. This repository serves as a portfolio overview of the system I built and maintain as the sole backend engineer since 2021.

## What It Does

- Processes real-time sensor data from IoT devices deployed in vineyards (temperature, humidity, soil moisture, leaf wetness, rainfall)
- Delivers weather forecasts, disease risk alerts, and growth stage tracking to mobile (Android/iOS) and web clients
- Runs 17 scientific algorithm modules for agricultural decision support

## Tech Stack

```
Framework:        Falcon (Python)
Database:         PostgreSQL (JSONB, indexing, replication)
API:              75+ REST endpoints, versioned (v1.0–v1.7), token-based auth
Data Pipeline:    ETL every 5 min — binary packet unpacking → raw storage → hourly/daily calculations → push notifications
External APIs:    Met.no, Meteostat, Davis WeatherLink, Wunderground, FieldClimate, Seed Studio LoRaWAN
Algorithms:       Disease risk models (5 vine diseases), BBCH phenology, FAO-56 evapotranspiration, GDD/Winkler/Huglin indices
Notifications:    Firebase Cloud Messaging, 8 languages (EN, SR, IT, ES, HR, SL, RO, HU) via Weblate
DevOps:           Docker Compose (backend + PostgreSQL + 3 frontends), Gunicorn (6 workers), 7 cron jobs
Monitoring:       Packet delivery tracking, battery/RSSI alerts, data completeness validation
```

## Architecture

```
IoT Sensors → Binary Packets → Unpack (every 5min) → Raw Data DB
                                                          ↓
Weather APIs → Forecast DB ──→ Hourly Calc Engine ──→ Derived Data → Push Notifications
                                                          ↓
                                              Mobile/Web API (75+ endpoints)
```

## Scale

- Multi-country deployment (vineyards across Europe)
- 6 external data source integrations
- 20+ state variables tracked per monitored field
- 30+ query classes with parameterized SQL
- 8-language localization managed via Weblate
