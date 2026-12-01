# truck-uav-pv-environments
# Truck-UAV delivery environments with distributed PV charging

This repository reproduces the synthetic and Shenzhen simulation environments used in the routing and energy management study. Each instance describes a 12-hour delivery day with fixed truck timetables, candidate UAV sorties and shared charging stations. The release covers environment construction and the experimental inputs.

## Quick start

Run these commands from the repository root with Python 3.10 or newer. The generator uses the Python standard library and the local input files.

```sh
python environment.py list
python environment.py verify --regenerate
python environment.py generate shenzhen_community --seed 20260728 --out outputs/community.json
```

The second command checks the SHA-256 digest of each archive, regenerates all 18 instances and compares their contents. Verification normalizes evaluation labels in the metadata and two optional descriptive order fields in older exports. Orders, candidate sorties, truck schedules, weather, PV and station records are compared.

## Experimental instances

Each family contains three paired base instances. Seeds identify the generator draws. Use `instances/*.json.gz` directly or read them with Python's `gzip.open(path, "rt", encoding="utf-8")` and `json.load`. The manifest lists the dimensions, filename and digest of every instance.

| Family | Seeds | Construction |
| --- | --- | --- |
| `synthetic_small_normal` | 20260801, 20260802, 20260803 | Small fleet with corridor-based deliveries |
| `synthetic_small_stress` | 20260901, 20260902, 20260903 | Small fleet with clustered releases and tight truck handoffs |
| `synthetic_medium_normal` | 20260811, 20260812, 20260813 | Medium fleet with corridor-based deliveries |
| `synthetic_medium_stress` | 20260911, 20260912, 20260913 | Medium fleet with clustered releases and tight handoffs |
| `shenzhen_community` | 20260728, 20260730, 20260731 | Community demand and fleet density on the Pingshan network |
| `shenzhen_street` | 20260729, 20260730, 20260731 | Higher demand, stop density and fleet size in the same window |

## Reading an instance

- `metadata` and `environment` identify the seed, family, horizon and environmental conditions. Local coordinates are in kilometres.
- `orders` records pickup, delivery, load, release time, deadline and the candidate station. Regional orders are simulated from mapped points of interest and building centroids.
- `trucks` records fixed routes, repeated visits and the available onboard UAV replenishment resource. `uavs` records payload capacity and battery limits.
- `low_altitude_arcs` and `sorties` describe flight legs and screened combinations of order, launch visit, recovery visit and optional charging station. A candidate sortie is an option available before optimization.
- `stations` and `pv_timeseries` describe interfaces, storage, available solar power and grid prices. Event times are minutes from 08:00. Dispatch uses 72 ten-minute intervals. Some exported series also include the 20:00 boundary record.
- The archived UAV battery, flight-energy and onboard replenishment fields use the generator's internal energy unit. Multiply by **0.025** to obtain kWh. Station PV and interface power are in kW. Station ESS energy is already in kWh.

Generator source is in `generators/`. Input provenance, attribution and the regional reconstruction procedure are documented in [DATA_SOURCES.md](DATA_SOURCES.md).
