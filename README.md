# Home Assistant – Smart Home Dashboard

A clean, dark-mode Home Assistant dashboard focused on **at‑a‑glance room climate**, **quick navigation**, and an **hourly electricity price chart**.

![Dashboard screenshot](assets/screenshot-dashboard.jpg)

---

## Overview

This dashboard uses **Mushroom** cards for a modern look and **ApexCharts** to visualize the electricity price (hourly). The layout includes:
- A **header chip row** (people at home, lights on, solar power, net power)
- **Room tiles** for Woonkamer, Keuken, Kantoor, and Tuin (temperature & humidity)
- An **electricity price chart** titled _Stroomprijs_ (today)
- A **bottom quick‑nav bar** (icons for alarm, climate, car/garage, lights, energy, etc.)

> ⚠️ **Entity placeholders:** The YAML uses placeholder entity IDs (e.g., `sensor.people_home`). Replace them with your entities before importing.

---

## Prerequisites

- **Home Assistant** 2023.12+ (YAML mode supported)
- **HACS** (Home Assistant Community Store)
- The following **custom cards** (install via HACS):
  - **Mushroom** cards (`mushroom`)
  - **ApexCharts Card** (`apexcharts-card`)
  - **Card Mod** (`card-mod`) – optional for extra styling
  - **Layout Card** (`layout-card`) – optional if you want strict grid behavior
- **Integrations / Entities expected**
  - Presence counter: `sensor.people_home` (e.g., template or helper counting `person.*` in `home`)
  - Lights on counter: `sensor.lights_on` (e.g., template or [light] group count)
  - Solar production: `sensor.solar_power` (W)
  - Net power: `sensor.net_power` (W or kW)
  - Per‑room temp/humidity (e.g., `sensor.woonkamer_temperature`, `sensor.woonkamer_humidity`, etc.)
  - **Electricity price** sensor with hour slots:
    - Example sources: Nordpool, Tibber, EnergyZero, Octopus, etc.
    - The included chart expects a Nordpool‑style sensor with `raw_today` (and optionally `raw_tomorrow`) attributes. Update the entity ID accordingly.

---

## Installation

1. **Install dependencies** above via HACS and reload your browser cache.
2. Copy this repo to your Home Assistant `config` folder, for example:
   ```
   config/
     dashboards/
       home.yaml
     themes/
       my_dashboard_dark.yaml
     www/
       (optional — if hosting assets yourself)
   ```
3. **Replace the placeholder entities** in `dashboards/home.yaml` with your own.
4. (Optional) Enable the theme in your `configuration.yaml`:
   ```yaml
   frontend:
     themes: !include_dir_merge_named themes
   ```
   Then select **My Dashboard Dark** in your profile.
5. Create a **new dashboard** in Home Assistant → *Settings → Dashboards → + Add Dashboard*.
   - Choose **YAML mode** and point it to `dashboards/home.yaml`.
6. Refresh Lovelace and enjoy!

---

## File Structure

```
.
├── assets/
│   └── screenshot-dashboard.jpg
├── dashboards/
│   └── home.yaml
├── themes/
│   └── my_dashboard_dark.yaml
├── .gitignore
├── LICENSE
└── README.md
```

---

## Customization tips

- Change room names, icons and colors in each **Mushroom Template Card**.
- Swap the electricity price entity to your provider (e.g., `sensor.tibber_current_price` with a different chart config).
- Add more views and link them in the bottom **chips** bar (`navigate` actions).

---

## Credits

Design inspired by and credit to **[My Smart Home](https://www.youtube.com/@My_Smart_Home)**.

---

## License

This project is released under the MIT License (see `LICENSE`).
