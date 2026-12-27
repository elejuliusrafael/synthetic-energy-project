# Synthetic energy dataset for Southeast Asian buildings

Julius Rafael Ele

This project simulates one year of hourly electricity use for 51 commercial and institutional buildings in five Southeast Asian countries, then analyzes it. Half of the 10 sites are in Metro Manila. Real building meter data is rarely public, so the dataset gives analysts something realistic to test methods on before they work with live data.

The generator uses published 2023 tariffs, grid reliability figures, emission factors, holidays, and climate normals. The analysis covers energy intensity, tariffs, maintenance, faulty meter readings, and hourly load prediction.

**All of the data is synthetic.** The findings below describe the simulation. They are not measurements of real buildings.

## Main findings

- **A simple rule beat the machine learning model at finding faulty readings.** Flagging readings more than three standard deviations from a building's average scored F1 0.932. Isolation Forest scored 0.905 and raised 118 false alarms, 116 of them in hospitals.
- **Cooling is the largest load in every building type.** Median HVAC share runs between 45% in hospitals and 60% in mixed-use buildings.
- **Load prediction improved on the simple baseline.** The model's average error was 67.8 kWh, 31% lower than the 98.1 kWh from assuming that the next hour matches the last one.
- **Philippine peak power costs about twice the off-peak rate.** The 2023 Meralco generation charge averages 0.133 USD/kWh at peak and 0.064 USD/kWh off-peak. This comes from published rates, not from the simulation.

![Average hourly load by building type](figures/load_profile.png)

*Average hourly load by building type. Demand rises with occupancy and midday heat.*

## What is in this repository

| File | Purpose |
| --- | --- |
| [`energy_dataset_generator.ipynb`](energy_dataset_generator.ipynb) | Simulates the buildings, checks the results, and exports 12 CSV tables. |
| [`energy_analytics.ipynb`](energy_analytics.ipynb) | Validates one exported dataset, then runs the analysis and charts. |
| [`figures/`](figures) | Charts and dashboard images used on this page. |
| [`requirements.txt`](requirements.txt) | Python packages. |
| [`LICENSE`](LICENSE) | MIT license. |

Both notebooks are saved with their outputs, so you can read the results on GitHub without running anything. The dataset is about 307 MB and is not included. The generator recreates it.

## Run it yourself

You need Python, about 3 GB of free memory, and 350 MB of disk space. The saved outputs come from Python 3.14.3 with NumPy 2.5.5, pandas 3.1.1, SciPy 1.18.1, scikit-learn 1.9.1, and Matplotlib 3.11.2.

1. Create an environment and install the packages. These commands are for Windows PowerShell.

   ```powershell
   py -m venv .venv
   .\.venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   jupyter lab
   ```

2. Run all cells in `energy_dataset_generator.ipynb`. It writes the dataset to `output/portfolio_<timestamp>/`.
3. In `energy_analytics.ipynb`, set `DATASET_RUN_ID` in the first configuration cell to the name of that new folder.
4. Run all cells in `energy_analytics.ipynb`. Tables and charts are saved inside the dataset folder.

Each notebook took two to three minutes on the development laptop. The seed is fixed at 42, so the simulated values and quality checks repeat. Building and event IDs change with every run. Because the IDs also set the row order, the prediction scores can shift slightly, by about 0.1 kWh.

## Dashboard

The same tables feed a four-page Power BI report.

**Executive EUI and load**

![Power BI page with energy intensity, load, cost, and emissions](figures/powerbi-1-executive.jpg)

**Meter quality and telemetry**

![Power BI page with meter quality flags and anomaly rates](figures/powerbi-2-meter-quality.jpg)

**Tariff and control response**

![Power BI page with load by tariff period and control events](figures/powerbi-3-tariff-control.jpg)

**Equipment and maintenance**

![Power BI page with equipment age and maintenance events](figures/powerbi-4-maintenance.jpg)

## How the simulation works

Each hour, weather and occupancy drive the load of every building. Building age, envelope, equipment health, and control settings adjust that load. The generator then applies solar output, outages, tariffs, and emissions, and passes the result through imperfect meters.

```mermaid
flowchart LR
    W[Weather] --> L[Building load]
    O[Occupancy] --> L
    B[Building and equipment] --> L
    M[Maintenance] --> L
    C[Control events] --> L
    L --> G[Grid import]
    S[Solar and outages] --> G
    G --> T[Cost and emissions]
    L --> R[Meter readings with noise and faults]
    G --> R
```

### Published inputs

| Country | Share of sites | Peak / off-peak price (USD/kWh) | Grid emission factor (kgCO₂/kWh) | Outages per year | Outage minutes per year |
| --- | --- | --- | --- | --- | --- |
| Philippines | 50% | 0.133 / 0.064 | 0.6935 | 1.19 | 123.71 |
| Singapore | 20% | 0.193 / 0.112 | 0.412 | 0.008 | 0.14 |
| Malaysia | 10% | 0.121 / 0.090 | 0.760 | 0.80 | 46.10 |
| Thailand | 10% | 0.120 / 0.075 | 0.4682 | 1.46 | 27.58 |
| Vietnam | 10% | 0.183 / 0.059 | 0.6592 | 2.29 | 223.58 |

Prices are 2023 day-weighted averages of published energy rates, converted with World Bank 2023 exchange rates. The Philippine price is the Meralco generation charge only. Vietnam also has a middle rate of 0.105 USD/kWh. The Philippine emission factor is an operating margin for the Luzon-Visayas grid.

Monthly temperatures follow 1991 to 2020 station normals. The daily temperature and humidity cycle is timed to match 2023 hourly data from NASA POWER.

![Average temperature by hour and country](figures/diurnal_temp.png)

*Average temperature by hour. Every country peaks at 12:00 or 13:00 local time.*

## Results

### Energy use by building type

Energy use intensity (EUI) is annual electricity use divided by floor area.

| Building type | Buildings | Mean EUI (kWh/m²/year) | Spread (CV) | Median HVAC share |
| --- | --- | --- | --- | --- |
| Hotel | 5 | 417.5 | 21.2% | 56.4% |
| Hospital | 4 | 356.2 | 8.2% | 44.7% |
| Mixed-use | 8 | 325.7 | 16.9% | 60.0% |
| Office | 15 | 301.3 | 22.3% | 56.6% |
| Retail | 10 | 291.2 | 17.7% | 48.7% |
| Education | 9 | 204.5 | 22.3% | 48.1% |

All six averages fall inside the ranges set for the generator. Those ranges are design targets, so passing them shows that the generator behaves as intended.

![Annual energy use intensity by building](figures/annual_eui.png)

*Annual EUI for each building against the generator's target range.*

### Faulty meter readings

The generator injects known faults, which makes it possible to score a detector. Both methods below were tested on October to December, after setting their baselines on January to September.

| Method | Precision | Recall | F1 | PR-AUC |
| --- | --- | --- | --- | --- |
| Three-standard-deviation rule | 0.994 | 0.878 | 0.932 | 0.970 |
| Isolation Forest | 0.874 | 0.938 | 0.905 | 0.966 |

The Isolation Forest catches slightly more faults but raises many more false alarms. For routine screening, the simple rule is the better choice here. Neither method was scored on slow sensor drift, because the generator leaves drift unflagged.

### Hourly load prediction

A Gradient Boosting model was trained on January to September and tested on October to December.

| Model | Average error (MAE, kWh) | RMSE (kWh) | R² |
| --- | --- | --- | --- |
| Gradient Boosting | 67.8 | 423.3 | 0.557 |
| Same as the previous hour | 98.1 | 589.9 | 0.140 |
| Same as this hour yesterday | 154.9 | 615.5 | 0.064 |

Injected faults cause much of the remaining error. On valid readings alone, R² rises to 0.979 and average error falls to 41.8 kWh. That score is high partly because the model sees the same weather and schedules that generated the load. It should not be read as real forecasting skill.

### Tariffs, control events, and maintenance

- During dynamic-price hours, buildings used 21.2 kWh less on average than in comparable hours (95% interval: 9.1 to 31.4 kWh). The generator includes a price response by design.
- Load-shedding events cut simulated demand by a median of 7.5%. The metered before-and-after difference is only 2.7 kWh, because weather and schedules change at the same time.
- Older equipment needs more unscheduled maintenance (rank correlation 0.631, 95% interval: 0.547 to 0.696).
- Rooftop solar on 14 buildings supplies 1.1% of the electricity used.

### Do the built-in relationships survive the noise?

These tests check that the intended relationships are still visible after noise, faults, and hidden factors are added. Each correlation is calculated within buildings. The intervals account for buildings sharing a site.

| Relationship | Rank correlation | 95% interval |
| --- | --- | --- |
| Hotter hours and HVAC use | 0.949 | 0.898 to 0.962 |
| Actual occupancy and lighting | 0.799 | 0.646 to 0.812 |
| Scheduled occupancy and lighting | 0.776 | 0.364 to 0.783 |
| Actual occupancy and plug loads | 0.880 | 0.864 to 0.886 |
| Scheduled occupancy and plug loads | 0.794 | 0.507 to 0.808 |

## Quality checks

The export passes all 86 structural checks, and all 12 CSV files match the data in memory when read back. Of the 15 generator checks, 14 pass and one returns a warning. The spread between the four hospitals is 8.2%, below the 15% to 25% target.

The generator was also run with eight random seeds (42 to 49). Seven runs had no failed checks. Seed 44 failed the end-use check because its hospitals used slightly too much cooling (60.04% against a 60% limit) and too little plug and process load (28.9% against a 30% minimum).

Fourteen further runs changed one assumption at a time. Eleven had no failed checks. The other three pushed the mixed-use cooling share above its 60% limit: a cooling threshold 1 °C lower, half the critical load, and equipment that wears twice as fast. The cooling share is therefore the result most sensitive to the assumptions.

## Limitations

- **Synthetic data.** Published sources set many inputs, but the load model and its coefficients are the author's assumptions. The results have not been validated against metered buildings.
- **Small groups.** Each building type has 4 to 15 buildings, and Malaysia, Thailand, and Vietnam have one site each. Country and hospital comparisons are weak.
- **Faults stay in the totals.** Annual EUI includes injected spikes and estimated readings, as an uncleaned meter export would.
- **Simplified weather.** Solar irradiance follows one clear-sky curve for all countries. Malaysian and Vietnamese daily temperature ranges, and Vietnamese humidity, are assumptions.
- **Observational comparisons.** Tariff, control, and maintenance comparisons do not prove cause.
- **Incomplete calendars.** Three possible Malaysian substitute holidays and three Vietnamese January rest days were left out because their official notices were not confirmed.
- **Not modeled.** Battery dispatch, extreme disasters, and the effect of maintenance downtime on load are outside the simulation.

## Technical reference

The sections below hold the full data dictionary, equations, and sources. Select a heading to open it.

<details>
<summary><strong>Data model and dictionary</strong></summary>

```mermaid
erDiagram
    site_profile ||--o{ building_profile : contains
    site_profile ||--o{ hourly_weather : records
    site_profile ||--o{ hourly_tariff : prices
    building_profile ||--o{ equipment_inventory : houses
    building_profile ||--o{ hourly_occupancy : tracks
    building_profile ||--o{ control_events : receives
    building_profile ||--o{ hourly_meter_readings : meters
    equipment_inventory ||--o{ maintenance_events : undergoes
```

Three small summary tables describe the mix of countries, building types, and critical loads.

#### `site_profile` (10 rows, 10 columns)

| Feature | Type | Description |
| --- | --- | --- |
| `site_id` | string | Primary key identifying each site (`SITE_0001` to `SITE_0010`). |
| `country_code` | categorical | Country code (`PH`, `SG`, `MY`, `TH`, `VN`). |
| `climate_zone` | categorical | Climate classification (`tropical_wet`, `tropical_equatorial`, `tropical_savanna`, `tropical_monsoon`). |
| `latitude` | float | Site latitude in decimal degrees. |
| `longitude` | float | Site longitude in decimal degrees. |
| `elevation` | float | Elevation above sea level in `m`. |
| `timezone` | string | Local IANA timezone for operations and timestamps. |
| `utility_type` | categorical | Utility market structure (`regulated`, `deregulated`). |
| `outage_risk_index` | float | Relative site outage exposure multiplier. |
| `baseline_grid_carbon` | float | Baseline grid carbon intensity in `kgCO₂/kWh`. |

#### `building_profile` (51 rows, 19 columns)

| Feature | Type | Description |
| --- | --- | --- |
| `building_id` | string | Primary key identifying each building (`BLDG_<UUID12>`). |
| `site_id` | string | Foreign key to `site_profile`. |
| `building_type` | categorical | Building archetype: `office`, `retail`, `hotel`, `hospital`, `education`, or `mixed_use`. |
| `gross_floor_area` | float | Gross floor area in `m²`. |
| `year_built` | int | Completion year (`1985` to `2022`). |
| `num_floors` | int | Floor count; used with `gross_floor_area` to compute roof footprint for PV sizing. |
| `occupancy_capacity` | int | Design occupancy capacity in persons. |
| `operating_schedule_type` | categorical | Schedule rule: `office_hours`, `24_7`, `retail_hours`, `extended_hours`, or `school_calendar`. |
| `hvac_system_type` | categorical | Cooling system: `central_chiller`, `split_ac`, `vrf`, or `none`. Sets HVAC load factor and asset types. |
| `lighting_power_density` | float | Installed lighting power density in `W/m²`. |
| `plug_load_density` | float | Installed plug and process power density in `W/m²`. |
| `window_to_wall_ratio` | float | Glazing-to-wall ratio. |
| `infiltration_ach` | float | Envelope air infiltration rate in air changes per hour (`ACH`). |
| `orientation_deg` | float | Building azimuth in degrees (`0` to `359`, schema-only). |
| `roof_exposure_factor` | float | Roof solar heat-gain exposure index. |
| `solar_pv_capacity` | float | Installed roof-sized solar PV capacity in `kWp` (`0` when no PV). |
| `battery_capacity` | float | Storage capacity metadata in `kWh` (schema-only; dispatch not simulated). |
| `critical_load_fraction` | float | Configured critical baseline load fraction preserved during disruptions. |
| `submetering_level` | categorical | Submetering coverage (`none`, `partial`, `full`). |

#### `equipment_inventory` (241 rows, 9 columns)

| Feature | Type | Description |
| --- | --- | --- |
| `equipment_id` | string | Primary key identifying each asset (`EQUIP_<UUID12>`). |
| `building_id` | string | Foreign key to `building_profile`. |
| `equipment_type` | categorical | Asset class: `chiller`, `ahu`, `pump`, `lighting_panel`, `refrigeration_unit`, `server_rack`, `split_ac`, or `vrf`. |
| `install_year` | int | Equipment installation year (`max(year_built, 2000)` to `2023`). |
| `rated_power` | float | Rated capacity in `kW`. |
| `design_efficiency` | float | Design efficiency or COP proxy (schema-only). |
| `maintenance_interval_days` | int | Nominal preventive maintenance cycle in days. |
| `expected_life_years` | int | Expected useful service life in years. |
| `control_strategy_type` | categorical | Control strategy (`manual`, `scheduled`, `sensor_based`; schema-only). |

HVAC equipment selection follows `hvac_system_type`: `central_chiller` assigns chillers, AHUs, and pumps; `vrf` assigns VRF units and AHUs; `split_ac` assigns split AC units; `none` assigns no HVAC assets.

#### `hourly_weather` (87,600 rows, 14 columns)

| Feature | Type | Description |
| --- | --- | --- |
| `site_id` | string | Foreign key to `site_profile` (composite key with `timestamp`). |
| `timestamp` | datetime | Site-local hourly timestamp. |
| `dry_bulb_temp` | float | Outdoor dry-bulb temperature in `°C`. |
| `relative_humidity` | float | Relative humidity in `%` (`0` to `100`). |
| `solar_irradiance` | float | Global horizontal irradiance in `W/m²` (exactly `0` outside `06:00` to `18:00`). |
| `rainfall` | float | Hourly rainfall in `mm`. |
| `cloud_cover` | float | Cloud cover in `%` (`0` to `100`). |
| `wind_speed` | float | Wind speed in `m/s`. |
| `cooling_degree` | float | Excess temperature above `base_temp` in `°C·h`. |
| `apparent_temp` | float | Apparent outdoor temperature in `°C`. |
| `is_holiday` | int | Binary holiday flag (`0` or `1`). |
| `day_of_week` | int | ISO day of week (`1` Monday to `7` Sunday). |
| `hour_of_day` | int | Hour of day (`0` to `23`). |
| `month` | int | Calendar month (`1` to `12`). |

#### `hourly_tariff` (87,600 rows, 7 columns)

| Feature | Type | Description |
| --- | --- | --- |
| `site_id` | string | Foreign key to `site_profile` (composite key with `timestamp`). |
| `timestamp` | datetime | Site-local hourly timestamp. |
| `tou_period` | categorical | Time-of-use period (`off_peak`, `shoulder`, `peak`). |
| `price_per_kwh` | float | Electricity rate in USD-equivalent `currency/kWh`. |
| `demand_charge_flag` | int | Binary indicator for demand-charge windows (`0` or `1`). |
| `dynamic_price_event_flag` | int | Binary indicator for critical dynamic pricing hours (`0` or `1`). |
| `carbon_intensity` | float | Hourly grid carbon intensity in `kgCO₂/kWh`. |

#### `hourly_occupancy` (446,760 rows, 7 columns)

| Feature | Type | Description |
| --- | --- | --- |
| `building_id` | string | Foreign key to `building_profile` (composite key with `timestamp`). |
| `timestamp` | datetime | Site-local hourly timestamp. |
| `scheduled_occupancy_ratio` | float | Planned occupancy ratio (`0` to `1`). |
| `actual_occupancy_count` | int | Realized headcount in persons. |
| `after_hours_flag` | int | Binary flag for positive occupancy outside peak hours (`0` or `1`). |
| `special_event_flag` | int | Binary flag for occupancy-boosting events (`0` or `1`). |
| `remote_work_factor` | float | Onsite attendance reduction factor (`0` to `0.5`). |

#### `control_events` (951 rows, 7 columns)

| Feature | Type | Description |
| --- | --- | --- |
| `control_event_id` | string | Primary key identifying each control event (`CE_<UUID12>`). |
| `building_id` | string | Foreign key to `building_profile`. |
| `timestamp_start` | datetime | Control event start timestamp (peak hours by construction). |
| `timestamp_end` | datetime | Control event end timestamp (`0.5` to `4.0` hours after start). |
| `control_type` | categorical | `setpoint_adjustment`, `hvac_reset`, `lighting_dimming`, or `load_shedding`. |
| `control_magnitude` | float | Fractional operational adjustment (`0.05` to `0.40`). |
| `trigger_type` | categorical | `tariff_response`, `manual_override`, `weather_condition`, or `system_fault`. |

#### `maintenance_events` (1,437 rows, 6 columns)

| Feature | Type | Description |
| --- | --- | --- |
| `maintenance_event_id` | string | Primary key identifying each maintenance event (`ME_<UUID12>`). |
| `equipment_id` | string | Foreign key to `equipment_inventory`. |
| `timestamp` | datetime | Maintenance event timestamp. |
| `maintenance_type` | categorical | `preventive`, `corrective`, or `emergency`. |
| `downtime_hours` | float | Descriptive downtime duration in hours (does not alter simulated load). |
| `restoration` | float | Fraction of equipment health deficit restored (`0` to `1`). |

#### `hourly_meter_readings` (3,127,320 rows, 10 columns)

| Feature | Type | Description |
| --- | --- | --- |
| `building_id` | string | Foreign key to `building_profile` (composite key with `timestamp` and `meter_type`). |
| `timestamp` | datetime | Site-local hourly timestamp. |
| `meter_type` | categorical | `electricity_total`, `hvac`, `lighting`, `plug_process`, `solar_generation`, `grid_import`, or `grid_export`. |
| `energy` | float | Metered interval energy in `kWh`. |
| `demand` | float | Metered average demand in `kW` (equals `energy` for `Δt = 1 h`). |
| `cost_amount` | float | True-import electricity cost on `grid_import` rows in USD-equivalent currency (`0` on other channels). |
| `emissions` | float | True-import emissions on `grid_import` rows in `kgCO₂` (`0` on other channels). |
| `estimated_flag` | int | Binary flag for flatline block reads (`0` or `1`). |
| `anomaly_flag` | int | Binary flag for injected spikes or dropouts (`0` or `1`). |
| `quality_flag` | categorical | `valid`, `estimated`, or `suspect`. `estimated` takes precedence over `suspect`. |

#### `country_mix_summary` (5 rows, 5 columns)

| Feature | Type | Description |
| --- | --- | --- |
| `country_code` | categorical | Primary key joining to `site_profile.country_code`. |
| `target_share` | float | Configured portfolio site share by country. |
| `realized_share` | float | Realized site share in the export. |
| `delta_pct_pt` | float | Difference between realized and target share in percentage points. |
| `count` | int | Site count for the country. |

#### `building_type_mix_summary` (6 rows, 5 columns)

| Feature | Type | Description |
| --- | --- | --- |
| `building_type` | categorical | Primary key joining to `building_profile.building_type` and `critical_load_share_summary.building_type`. |
| `target_share` | float | Configured portfolio building share by archetype. |
| `realized_share` | float | Realized building share in the export. |
| `delta_pct_pt` | float | Difference between realized and target share in percentage points. |
| `count` | int | Building count for the archetype. |

#### `critical_load_share_summary` (6 rows, 4 columns)

| Feature | Type | Description |
| --- | --- | --- |
| `building_type` | categorical | Key linking 1-to-1 with `building_type_mix_summary`. |
| `building_count` | int | Number of buildings in the archetype. |
| `configured_critical_fraction_param` | float | Mean `critical_load_fraction` input parameter by archetype. |
| `avg_critical_share_of_total_load` | float | Mean realized ratio of `crit_load` to simulated `total_load`. |

</details>

<details>
<summary><strong>Equations and symbols</strong></summary>

#### Indices

| Symbol | Meaning |
| --- | --- |
| $s$ | Site index. |
| $b$ | Building index. |
| $e$ | Equipment index. |
| $t$ | Hourly timestamp index (`Δt = 1` hour). |
| $m$ | Meter-channel index across the seven `meter_type` values. |
| $s(b)$ | Site associated with building $b$. |
| $c(s)$ | Country associated with site $s$. |
| $a(b)$ | Archetype associated with building $b$. |

#### Symbols

| Symbol | Meaning |
| --- | --- |
| $T_{s,t},\ T_{s}^{\text{base}}$ | Dry-bulb temperature and site base cooling temperature (`°C`). |
| $RH_{s,t},\ RH_{s}^{\text{base}},\ HE_{s,t}$ | Relative humidity (`%`), country baseline humidity, and humidity excess $\max(RH_{s,t} - RH_s^{\text{base}}, 0)$. |
| $S_{s,t},\ M_{c(s)}^{\text{wet}},\ CC_{s,t}$ | Seasonal cosine cycle, country wet-season peak month index, and cloud cover (`%`). |
| $CSI_t,\ SI_{s,t},\ SI^{\text{ref}}$ | Clear-sky irradiance, realized solar irradiance (`W/m²`), and daylight reference irradiance (`600 W/m²`). |
| $WS_{s,t},\ CD_{s,t},\ AT_{s,t}$ | Wind speed (`m/s`), cooling degree (`°C·h`), and apparent temperature (`°C`). |
| $SOR_{b,t},\ AOR_{b,t},\ AOC_{b,t},\ OR_{b,t}$ | Scheduled occupancy ratio, actual occupancy rate, actual count, and realized ratio $AOC_{b,t}/\max(C_b, 1)$. |
| $C_b,\ RWF_{b,t},\ AHF_{b,t},\ SE_{b,t}$ | Occupancy capacity, remote-work factor, after-hours flag, and special-event flag. |
| $GFA_b,\ NF_b,\ YB_b,\ BA_b$ | Gross floor area (`m²`), floor count, completion year, and capped building age (`≤ 50` years). |
| $WWR_b,\ INF_b,\ REF_b,\ BF_b$ | Window-to-wall ratio, infiltration (`ACH`), roof exposure factor, and building shell multiplier. |
| $LPD_b,\ PPD_b,\ PV_b,\ \rho_b$ | Lighting power density (`W/m²`), plug power density (`W/m²`), solar PV capacity (`kWp`), and roof coverage share. |
| $IY_e,\ L_e,\ RP_e,\ EA_{e,t}$ | Equipment install year, expected life (`years`), rated power (`kW`), and equipment age (`years`). |
| $H_{e,t},\ R_{e,t},\ \omega_{\text{day}},\ HH_{b,t}$ | Equipment health `[0, 1]`, maintenance restoration, daily wear rate (`0.002`), and building HVAC health. |
| $HF_{b,t},\ CF_{b,t},\ COMF_b$ | Health penalty factor, control-quality factor, and comfort-preference factor. |
| $\lambda_b^{(\text{scale})},\ \lambda_b^{(\text{hvac type})},\ \lambda_b^{(\text{light})},\ \lambda_b^{(\text{plug})}$ | Combined EUI scale factor, HVAC system load factor, and stochastic lighting/plug multipliers. |
| $I_{b,t}^{\text{HVAC}},\ HVAC_{b,t},\ LIGHT_{b,t},\ PP_{b,t}$ | HVAC intensity (`W/m²`), post-control HVAC, lighting, and plug/process loads (`kWh`). |
| $DR_{b,t},\ CB_b,\ CL_{b,t},\ \lambda_b^{(\text{crit})}$ | Dynamic-price response fraction, critical baseline (`kW`), critical load (`kWh`), and critical load fraction. |
| $TL_{b,t},\ SG_{b,t},\ \pi_b,\ AV_{b,t}$ | Total building demand, solar generation (`kWh`), solar performance ratio, and PV availability factor. |
| $SU_{b,t},\ GI_{b,t}^{\text{pre}},\ GI_{b,t},\ GE_{b,t}$ | Onsite solar used, pre-outage grid import, final grid import, and grid export (`kWh`). |
| $OF_{s,t},\ BP_{b,t},\ SL_{b,t},\ CURT_{b,t}$ | Site outage flag, backup power (`kWh`), served load (`kWh`), and curtailed load (`kWh`). |
| $P_{s,t},\ CI_{s,t},\ COST_{b,t},\ EMI_{b,t}$ | Electricity price (`currency/kWh`), carbon intensity (`kgCO₂/kWh`), cost, and emissions (`kgCO₂`). |
| $TU_{b,t,m},\ ME_{b,t,m},\ DEM_{b,t,m}$ | True channel energy (`kWh`), metered energy (`kWh`), and metered demand (`kW`). |
| $MB_{b,m},\ NM_{b,t,m},\ NA_{b,t,m},\ \delta_{b,t,m}^{(\text{drift})}$ | Channel bias, multiplicative noise, additive noise, and silent linear drift ramp (`kWh`). |
| $EF_{b,t,m},\ AF_{b,t,m},\ QF_{b,t,m}$ | Estimated-read flag, anomaly flag, and quality classification (`valid`, `estimated`, `suspect`). |
| $U_b^{(\text{beh})},\ U_b^{(\text{env})},\ U_e^{(\text{fault})},\ U_b^{(\text{ctrl})},\ U_b^{(\text{comfort})},\ U_b^{(\text{res})}$ | Six latent omitted variables for behavior, envelope quality, fault propensity, control quality, comfort, and backup readiness. |

#### Weather conditions

Hourly site weather follows an AR(1) residual process around monthly and hourly country means:

$`\displaystyle T_{s,t} = \mu_{s,\text{month}(t),\text{hour}(t)}^{(T)} + \phi_{T}\left( T_{s,t - 1} - \mu_{s,\text{month}(t - 1),\text{hour}(t - 1)}^{(T)} \right) + \varepsilon_{s,t}^{(T)}`$

$`\displaystyle RH_{s,t} = \min\left( \max\left( \mu_{s,\text{month}(t),\text{hour}(t)}^{(RH)} + \phi_{RH}\left( RH_{s,t - 1} - \mu_{s,\text{month}(t - 1),\text{hour}(t - 1)}^{(RH)} \right) + \varepsilon_{s,t}^{(RH)}, 0 \right), 100 \right)`$

$`\displaystyle S_{s,t} = \cos\left( \frac{2\pi\left( \text{month}(t) - M_{c(s)}^{\text{wet}} \right)}{12} \right)`$

$`\displaystyle CC_{s,t} = \min\left( \max\left( \mathcal{N}\left( 40 + 20S_{s,t}, 15^{2} \right), 0 \right), 100 \right)`$

$`\displaystyle CSI_{t} = 900\sin\left( \frac{\pi(\text{hour}(t) - 6)}{12} \right)\ \text{if } 6 \le \text{hour}(t) \le 18,\ \text{otherwise } 0`$

$`\displaystyle SI_{s,t} = \max\left( 0, CSI_{t}\left( 1 - \frac{CC_{s,t}}{100} \right) + \varepsilon_{s,t}^{(SI)} \right)\ \text{if } CSI_{t} \gt 0,\ \text{otherwise } 0`$

$`\displaystyle CD_{s,t} = \max\left( T_{s,t} - T_{s}^{\text{base}}, 0 \right)`$

$`\displaystyle HE_{s,t} = \max\left( RH_{s,t} - RH_{s}^{\text{base}}, 0 \right)`$

$`\displaystyle AT_{s,t} = g_{T}\left( T_{s,t}, RH_{s,t}, WS_{s,t} \right)`$

Wind speed follows $\text{Lognormal}(0.8, 0.5)$ and rain occurs with hourly probability $0.30 + 0.15 S_{s,t}$ (gamma amount $\Gamma(1.5, 1.5)$ when raining).

#### Occupancy behavior

Occupancy combines planned schedule ratios with remote-work reductions, special events, and binomial realizations:

$`\displaystyle AOR_{b,t} = \min\left( 1, \max\left( 0, SOR_{b,t}\left( 1 - RWF_{b,t} \right) + SE_{b,t}^{(\text{boost})} + \epsilon_{b,t}^{\text{occ}} \right) \right)`$

where $SE_{b,t}^{(\text{boost})} \sim U[0.05, 0.20]$ when $SE_{b,t} = 1$ and $0$ otherwise. Realized occupant count and ratio are:

$`\displaystyle AOC_{b,t} \sim \text{Binomial}\left( C_{b}, AOR_{b,t} \right)`$

$`\displaystyle OR_{b,t} = \frac{AOC_{b,t}}{\max(C_b, 1)}`$

For `school_calendar` buildings, $SOR_{b,t} = 0.80$ during peak hours on school days, $0.02$ during peak hours on non-school days, and $0$ outside peak hours, where a school day is a non-holiday weekday outside the country's explicit `CALENDARS_2023` school-break date ranges.

#### Building shell factor

Envelope characteristics map to a bounded shell multiplier at simulation start year $\text{year}_{\text{start}} = 2023$:

$`\displaystyle BA_{b} = \min\left( \text{year}_{\text{start}} - YB_{b}, 50 \right)`$

$`\displaystyle BF_{b} = \min\left( \max\left( 1 + d_{1}WWR_{b} + d_{2}INF_{b} + d_{3}REF_{b} + \frac{d_{4}BA_{b}}{50} + d_{5}U_{b}^{(\text{env})}, BF^{\min} \right), BF^{\max} \right)`$

#### Equipment health and maintenance

Equipment health initializes at $H_{e,0} = 1.0$, applies any maintenance restorations occurring at or before timestamp $t$, and wears continuously at a daily rate applied hourly:

$`\displaystyle EA_{e,t} = \max\left( 0, \text{year}(t) - IY_{e} \right)`$

$`\displaystyle \alpha_{e,t} = 1 + 0.015 \times \min(EA_{e,t}, 25)`$

$`\displaystyle H_{e,t}^{(\text{post})} = \min\left( \max\left( H_{e,t - 1} + R_{e,t}\left( 1 - H_{e,t - 1} \right), 0 \right), 1 \right)`$

$`\displaystyle H_{e,t} = \min\left( \max\left( H_{e,t}^{(\text{post})} - \frac{\omega_{\text{day}}}{24} \times \alpha_{e,t} \times \left( 1 + 0.2 U_{e}^{(\text{fault})} \right) + \varepsilon_{e,t}^{(H)}, 0 \right), 1 \right)`$

where $\omega_{\text{day}} = 0.002$ and $\varepsilon_{e,t}^{(H)} \sim \mathcal{N}(0, 0.002^{2})$. Maintenance events are generated before hourly health simulation using interval-driven preventive schedules (scaled by `0.70` past 70% expected life) and Poisson unscheduled events split into corrective or emergency via:

$`\displaystyle H_{e,0}^{(\text{init})} = \text{clamp}\left( 1 - \min\left( \frac{EA_{e,0}}{L_e}, 1 \right) - \frac{\max(U_e^{(\text{fault})}, 0)}{g_1}, 0, 1 \right)`$

$`\displaystyle P_{e,t}^{(\text{emergency})} = \text{sigmoid}\left( g_{0} + g_{1}\left( 1 - H_{e,0}^{(\text{init})} \right) + \frac{g_{2}EA_{e,t}}{L_{e}} \right)`$

Building HVAC health aggregates rated-power weights across the building's HVAC assets (`1.0` when a building has none):

$`\displaystyle HH_{b,t} = \frac{\sum_{e \in E_{b}^{(\text{hvac})}} RP_{e}H_{e,t}}{\sum_{e \in E_{b}^{(\text{hvac})}} RP_{e}}`$

#### HVAC, lighting, plug/process, and total load

Baseline end-use loads depend on weather, occupancy, envelope, health, latent multipliers, and archetype calibration scales:

$`\displaystyle HF_{b,t} = \min\left( \max\left( 1 + 0.12(1 - HH_{b,t}), 1.0 \right), 1.15 \right)`$

Because $HH_{b,t} \in [0, 1]$, the upper clamp `1.15` is unreachable; the realized maximum is `1 + 0.12 = 1.12`.

$`\displaystyle CF_{b,t} = \min\left( \max\left( 1 + 0.05\left( 1 - U_{b}^{(\text{ctrl})} \right), 0.94 \right), 1.10 \right)`$

$`\displaystyle COMF_{b} = \min\left( \max\left( 1 + 0.07 U_{b}^{(\text{comfort})}, 0.92 \right), 1.10 \right)`$

$`\displaystyle I_{b,t}^{\text{HVAC}} = \Phi_{b}^{\text{base}} + \Phi_{b}^{CD} CD_{s,t} + \Phi_{b}^{HE} HE_{s,t} + \Phi_{b}^{SI} \frac{SI_{s,t}}{1000} WWR_{b} + \Phi_{b}^{OR} OR_{b,t}`$

$`\displaystyle HVAC_{b,t}^{\text{raw}} = GFA_{b} \frac{I_{b,t}^{\text{HVAC}}}{1000} BF_{b} \cdot CF_{b,t} \cdot COMF_{b} \cdot HF_{b,t} \cdot \lambda_{b}^{(\text{scale})} \cdot \lambda_{b}^{(\text{hvac type})}`$

$`\displaystyle HVAC_{b,t}^{\text{base}} = \max\left( 0, w_b HVAC_{b,t - 1}^{\text{raw}} + (1 - w_b) HVAC_{b,t}^{\text{raw}} \right)`$

where $w_b = 0.50$ for `hospital` and $0.30$ otherwise, $\lambda_b^{(\text{scale})} = \text{building scale}_b \times \text{archetype scale}_b$ (`1.11` office, `0.60` retail, `0.72` hotel, `0.50` hospital, `0.99` education; mixed-use blends its two component scales by weight), and $\lambda_b^{(\text{hvac type})}$ is `0.70` for `none` and `1.00` otherwise. Cooling-degree intensity $\Phi_b^{CD}$ is an author calibration, set to `4.2` (office), `5.8` (retail), `5.5` (hotel), `8.2` (hospital), and `3.4` (education) $\text{W/(m}^2\cdot\text{°C)}$. Education sets `LPD` in `[6.0, 11.0]` and `PPD` in `[7.0, 16.0]` $\text{W/m}^2$. Lighting and plug/process baselines are:

$`\displaystyle DF_{s,t} = \min\left( \max\left( \frac{SI_{s,t}}{SI^{\text{ref}}}, 0 \right), 1 \right)`$

$`\displaystyle SI^{\text{ref}} = 600`$

$`\displaystyle LIGHT_{b,t}^{\text{base}} = \max\left( 0, GFA_{b}\frac{LPD_{b}}{1000}\left( l_{0} + l_{1}OR_{b,t} + l_{2}\left( 1 - DF_{s(b),t} \right) \right)\lambda_{b}^{(\text{light})}\lambda_{b}^{(\text{scale})} + \varepsilon_{b,t}^{(\text{light})} \right)`$

$`\displaystyle PP_{b,t}^{\text{base}} = \max\left( 0, GFA_{b} \frac{PPD_{b}}{1000}\left( p_{0} + p_{1}OR_{b,t} + p_{2}AHF_{b,t} + p_{3}U_{b}^{(\text{beh})} + p_{4}\epsilon_{b,t}^{(\text{plug})} \right) \lambda_{b}^{(\text{plug})} \lambda_{b}^{(\text{scale})} \right)`$

Each active control event reduces its target end uses by `control_magnitude` multiplied by the control-type weight and the fraction of the hour covered. Dynamic pricing hours (`dyn_price_flag = 1`) add response $DR_{b,t} = \text{clamp}(0.03 + 0.04(1 - U_b^{(\text{ctrl})}), 0, 0.10)$, weighted `0.70`, `0.25`, and `0.25` across HVAC, lighting, and plug/process with total reduction caps of `0.75`, `0.75`, and `0.50`. Adding critical baseload $CL_{b,t} = \lambda_b^{(\text{crit})} CB_b$ where $CB_b = GFA_b (PPD_b / 1000) \lambda_b^{(\text{scale})}$ yields total building load:

$`\displaystyle TL_{b,t} = HVAC_{b,t} + LIGHT_{b,t} + PP_{b,t} + CL_{b,t}`$

#### Solar generation, grid flows, and outages

Solar PV capacity is sized from roof footprint and generates power with performance ratio $\pi_b$ and availability $AV_{b,t}$:

$`\displaystyle PV_{b} = \frac{GFA_{b}}{NF_{b}} \times 0.5 \times 0.18 \times \rho_{b}`$

$`\displaystyle \rho_{b} \sim U[\rho^{\min}_{a(b)}, \rho^{\max}_{a(b)}] \text{ if PV installed, else } 0`$

$`\displaystyle SG_{b,t} = \max\left( 0, \frac{PV_{b}SI_{s(b),t}\pi_{b}AV_{b,t}}{\kappa^{(\text{solar})}} \right)`$

$`\displaystyle \pi_{b} = 0.80 \times U[0.90, 1.05]`$

$`\displaystyle \kappa^{(\text{solar})} = 1000`$

$`\displaystyle SU_{b,t} = \min(TL_{b,t}, SG_{b,t})`$

$`\displaystyle GI_{b,t}^{\text{pre}} = \max(TL_{b,t} - SG_{b,t}, 0)`$

$`\displaystyle GE_{b,t} = \max(SG_{b,t} - TL_{b,t}, 0)`$

During fractional-hour grid outages ($OF_{s,t} \in [0, 1]$, generated from Poisson(`SAIFI * risk`) events with Exponential(`SAIDI / SAIFI`) durations capped at 24 h), backup power $BP_{b,t} = U_b^{(\text{res})} CB_b \Delta t$ supplements critical load and onsite solar:

$`\displaystyle SL_{b,t} = (1 - OF_{s,t}) TL_{b,t} + OF_{s,t} \min(TL_{b,t}, CL_{b,t} + SU_{b,t} + BP_{b,t})`$

$`\displaystyle GI_{b,t} = (1 - OF_{s,t}) GI_{b,t}^{\text{pre}}`$

$`\displaystyle CURT_{b,t} = TL_{b,t} - SL_{b,t}`$

Non-critical served loads scale by $r_{b,t}^{(\text{served})} = \min\left(1, \frac{\max(SL_{b,t} - CL_{b,t}, 0)}{\max(HVAC_{b,t} + LIGHT_{b,t} + PP_{b,t}, 10^{-9})}\right)$ so that $HVAC_{b,t}^{(\text{served})} + LIGHT_{b,t}^{(\text{served})} + \left(PP_{b,t}^{(\text{served})} + CL_{b,t}\right) = SL_{b,t}$.

#### Cost, emissions, and metering

Costs and emissions derive from final grid import before meter noise:

$`\displaystyle COST_{b,t} = GI_{b,t} P_{s(b),t}`$

$`\displaystyle EMI_{b,t} = GI_{b,t} CI_{s(b),t}`$

True channel energy $TU_{b,t,m}$ maps directly to $SL_{b,t}$ (`electricity_total`), $HVAC_{b,t}^{(\text{served})}$ (`hvac`), $LIGHT_{b,t}^{(\text{served})}$ (`lighting`), $PP_{b,t}^{(\text{served})} + CL_{b,t}$ (`plug_process`), $SG_{b,t}$ (`solar_generation`), $GI_{b,t}$ (`grid_import`), and $GE_{b,t}$ (`grid_export`). Baseline noisy readings apply multiplicative noise, additive noise scaled by $\max(TU_{b,t,m}, 0.25)$, and optional linear sensor drift $\delta_{b,t,m}^{(\text{drift})}$ on flowing hours only:

$`\displaystyle ME_{b,t,m}^{\text{noisy}} = \max\left( 0, \max\left( 0, TU_{b,t,m}\left( 1 + MB_{b,m} + NM_{b,t,m} \right) + NA_{b,t,m} \right) + \delta_{b,t,m}^{(\text{drift})} \right)`$

when $TU_{b,t,m}$ is positive, and $0$ otherwise. Demand and the quality flag are:

$`\displaystyle DEM_{b,t,m} = \frac{ME_{b,t,m}}{\Delta t}`$

$`\displaystyle QF_{b,t,m} = \text{estimated}\ \text{if } EF_{b,t,m} = 1,\ \text{suspect}\ \text{if } EF_{b,t,m} = 0 \text{ and } AF_{b,t,m} = 1,\ \text{otherwise } \text{valid}`$

Four anomaly types are injected after baseline noise, on channels with nonzero annual flow.

| Anomaly type | Trigger | Magnitude | Flags and detection probability |
| --- | --- | --- | --- |
| Flatline | Per-day block probability `0.035`, length `2` to `6 h` | Meter value frozen at block start. | `estimated_flag = 1`, `quality_flag = estimated` (`estimated` overrides `suspect`). |
| Dropout | Per-day block probability `0.001`, length `1` to `3 h` | Multiplied by $U[0, 0.05]$ when block mean true flow `> 0.05`. | `anomaly_flag = 1`, `quality_flag = suspect` (`1.00`). |
| Spike | Per-hour probability `0.008` | Multiplied by $U[3.0, 8.0]$, $U[5.0, 12.0]$ (`electricity_total`), or $U[1.35, 2.25]$ (hospital total). | `anomaly_flag = 1`, `quality_flag = suspect` (`1.00`). |
| Sensor drift | `3%` of buildings, linear ramp over full year | Additive ramp up to $0.10 \times \overline{E}_{b,m}$. | Silent (`0.00`); sets no flag. |

#### Omitted latent variables

Six internal latent variables introduce confounding and cross-entity heterogeneity without being exported: $U_b^{(\text{beh})}$ (occupant behavior), $U_b^{(\text{env})}$ (envelope and maintenance quality), $U_e^{(\text{fault})}$ (equipment fault propensity), $U_b^{(\text{ctrl})}$ (control-system quality), $U_b^{(\text{comfort})}$ (comfort preference), and $U_b^{(\text{res})}$ (backup readiness).

</details>

<details>
<summary><strong>References</strong></summary>

ASHRAE. (n.d.). *Service life and maintenance cost database*.

Building and Construction Authority. (2021). *Listing of Building Energy Performance Data 2020* (2024) [Dataset]. data.gov.sg.

Building and Construction Authority. (2023). *Building energy benchmarking report 2023*.

Deru, M., Field, K., Studer, D., Benne, K., Griffith, B., Torcellini, P., Liu, B., Halverson, M., Winiarski, D., Rosenberg, M., Yazdanian, M., Huang, J., & Crawley, D. (2011). *U.S. Department of Energy commercial reference building models of the national building stock* (NREL/TP-5500-46861).

Energy Market Authority. (2024). *SAIDI and SAIFI (as of 2024)*.

Energy Market Authority. (2025). *Singapore energy statistics 2025: Chapter 2: Energy transformation*.

Global Solar Atlas. (n.d.). *Global Solar Atlas*.

International Energy Agency. (2022). *Roadmap towards sustainable and energy-efficient space cooling in the Association of Southeast Asian Nations*.

Li, H., Wang, Z., & Hong, T. (2021). *A synthetic building operation dataset*. Scientific Data.

Meralco. (2025). *Peak/Off-Peak program*.

Meralco. (2025). *One Meralco 2024 integrated report*.

National Aeronautics and Space Administration. (n.d.). *NASA POWER: Hourly API*.

Provincial Electricity Authority. (2023). *Electricity tariff*.

Singapore Department of Statistics. (2026). *Electricity tariff, monthly* [Dataset].

Suruhanjaya Tenaga / Energy Commission Malaysia. (2026). *Grid emission factor (GEF) in Malaysia, 2022 to 2024 (Provisional)*.

Tenaga Nasional Berhad. (2025). *Jadual tarif elektrik Semenanjung Jul 2025 to Dis 2027*.

Thailand Greenhouse Gas Management Organization. (2022). *Emission factor from electricity generation/consumption for greenhouse gas mitigation projects and activities*.

Vietnam Electricity. (2025). *Retail electricity tariff (Decision No. 1279/QD-BCT dated 9 May 2025 of Ministry of Industry and Trade)*.

Holiday and school-calendar sources are listed with their links in the generator notebook.

</details>
