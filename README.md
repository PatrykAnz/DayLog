# DayLog

Nightly sync of my Garmin and Withings health data into PostgreSQL.

> **Retired in October 2026.** The same data now reaches my dashboard through Home Assistant, so this project is no longer deployed or developed.

## How it worked

```
Garmin Connect ─┐
                ├─ Python jobs (Kubernetes CronJobs) ─ PostgreSQL (CloudNativePG)
Withings API ───┘            │
                      Azure Key Vault
```

- `backend/api/garmin.py`: steps, sleep, heart rate, stress, SpO2 and respiration
- `backend/api/withings.py`: weight and body composition, with the OAuth login flow
- `database/database.py`: one table per source, one row per day, repeated runs update the same row
- credentials and tokens live only in Azure Key Vault, read with `DefaultAzureCredential`

It ran on my [homelab](https://github.com/PatrykAnz/homelab) K3s cluster, deployed by ArgoCD.

## Known limitations

- Garmin login no longer works: the pinned `garminconnect` 0.2.30 depends on `garth`, which is deprecated. Reviving the sync needs `garminconnect` 0.3.20 or newer.
- Withings keeps only the last measurement of each day.
- Dependencies are frozen at the last deployed versions and have known vulnerabilities.
