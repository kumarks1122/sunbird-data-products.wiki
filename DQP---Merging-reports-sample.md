### DAILY METRICS

```
{
    "report_id": "daily_metrics",
    "data_store_location": "/mount/portal_data",
    "files": [
        {
            "main_file_path": "tn/daily_metrics.csv",
            "delta_file_path": "druid-reports/Desktop-Consumption-Daily-Reports/desktop/tn/2020-01-24.csv",
        }
    ],
    "merge": [{
        "name": [
            "QR Scans"
        ],
        "mode": "REPLACE",
        "dimensions": [
            "Date"
        ]
    }],
    "drop_old_based": [
        "Date"
    ],
    "merge_mode": "ADD",
    "rolling_file_age": "ACADEMIC_YEAR",
    "rolling_file_range": 1,
}
```

### ETB
```
{
    "report_id": "etb",
    "data_store_location": "/mount/portal_data",
    "files": [
        {
            "main_file_path": "tn/etb.csv",
            "delta_file_path": "druid-reports/Desktop-Consumption-Daily-Reports/desktop/tn/2020-01-24.csv",
        }
    ],
    "merge_mode": "REPLACE",
}
```

### Overall Content consumption
```
{
    "report_id": "etb",
    "data_store_location": "/mount/portal_data",
    "files": [
        {
            "main_file_path": "tn/overall_content_consumption.csv",
            "delta_file_path": "druid-reports/overall_content_consumption/tn/2020-01-24.csv",
        }
    ],
    "merge_mode": "REPLACE",
}
```