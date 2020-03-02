
### Desktop Consumption Daily Reports
```
{
    "report_id": "daily_metrics",
    "data_store_location": "/mount/portal_data",
    "files": [
        {
            "main_file_path": "tn/daily_metrics.csv",
            "delta_file_path": "druid-reports/Desktop-Consumption-Daily-Reports/desktop/tn/2020-01-24.csv",
        },
        {
            "main_file_path": "cbse/daily_metrics.csv",
            "delta_file_path": "druid-reports/Desktop-Consumption-Daily-Reports/desktop/cbse/2020-01-24.csv",
        }
    ],
    "merge": [{
        "name": [
            "Total Content Downloads",
            "Total time spent in hours",
            "Total Content Played",
            "Total Unique Devices On Desktop that played content",
            "Date"
        ],
        "mode": "replace",
        "dimensions": [
            "Date"
        ]
    }],
    "merge_mode": "ADD",
    "rolling_file_age": "ACADEMIC_YEAR",
    "rolling_file_range": 1
}
```




### Daily Metrics
```
{
    "report_id": "daily_metrics",
    "data_store_location": "/mount/portal_data",
    "files": [
        {
            "main_file_path": "tn/daily_metrics.csv",
            "delta_file_path": "druid-reports/Desktop-Consumption-Daily-Reports/desktop/tn/2020-01-24.csv",
        },
        {
            "main_file_path": "cbse/daily_metrics.csv",
            "delta_file_path": "druid-reports/Desktop-Consumption-Daily-Reports/desktop/cbse/2020-01-24.csv",
        }
    ],
    "merge": [{
        "name": [
            "Total QR scans",
            "Successful QR Scans",
            "Failed QR Scans",
            "Percentage (%) of Failed QR Scans",
            "Total Content Downloads",
            "Total Content Plays on App",
            "Total Devices that played content on App",
            "Content Play Time on App (in hours)",
            "Total Content Plays on Portal",
            "Total Devices that played content on Portal",
            "Content Play Time on Portal (in hours)",
            "Total Content Plays",
            "Total Devices that played content",
            "Total Content Play Time (in hours)",
        ],
        "mode": "replace",
        "dimensions": [
            "Date"
        ]
    }],
    "merge_mode": "ADD",
    "rolling_file_age": "ACADEMIC_YEAR",
    "rolling_file_range": 1
}
```



### District Weekly
```
{
    "report_id": "district_weekly",
    "data_store_location": "/mount/portal_data",
    "files": [
        {
            "main_file_path": "tn/daily_metrics.csv",
            "delta_file_path": "druid-reports/Desktop-Consumption-Daily-Reports/desktop/tn/2020-01-24.csv",
        },
        {
            "main_file_path": "cbse/daily_metrics.csv",
            "delta_file_path": "druid-reports/Desktop-Consumption-Daily-Reports/desktop/cbse/2020-01-24.csv",
        }
    ],
    "merge": [{
        "name": [
            "Unique Devices on app",
            "Unique Devices on portal",
            "Total Unique Devices",
            "Number of QR Scans on app",
            "Number of QR Scans on portal",
            "Total Number of QR Scans",
            "Number of Content Plays on app",
            "Number of Content Plays on portal",
            "Total Number of Content Plays"
        ],
        "mode": "replace",
        "dimensions": [
            "District",
            "Data as on Last day (Sunday) of the week"
        ]
    }],
    "drop_old_on": [
        "Data as on Last day (Sunday) of the week"
    ],
    "merge_mode": "ADD",
    "rolling_file_age": "ACADEMIC_YEAR",
    "rolling_file_range": 1
}
```



### District Monthly
```
{
    "report_id": "district_monthly.csv",
    "data_store_location": "/mount/portal_data",
    "files": [
        {
            "main_file_path": "tn/daily_metrics.csv",
            "delta_file_path": "druid-reports/Desktop-Consumption-Daily-Reports/desktop/tn/2020-01-24.csv",
        },
        {
            "main_file_path": "cbse/daily_metrics.csv",
            "delta_file_path": "druid-reports/Desktop-Consumption-Daily-Reports/desktop/cbse/2020-01-24.csv",
        }
    ],
    "merge_mode": "REPLACE",
    "rolling_file_age": "MONTH",
    "rolling_file_range": 1
}
```




### ETB textbook
```
{
    "report_id": "etb_textbook.csv",
    "data_store_location": "/mount/portal_data",
    "files": [
        {
            "main_file_path": "tn/daily_metrics.csv",
            "delta_file_path": "druid-reports/Desktop-Consumption-Daily-Reports/desktop/tn/2020-01-24.csv",
        },
        {
            "main_file_path": "cbse/daily_metrics.csv",
            "delta_file_path": "druid-reports/Desktop-Consumption-Daily-Reports/desktop/cbse/2020-01-24.csv",
        }
    ],
    "merge_mode": "REPLACE",
    "rolling_file_age": "WEEK",
    "rolling_file_range": 1
}
```




### ETB dialcode
```
{
    "report_id": "etb_dialcode.csv",
    "data_store_location": "/mount/portal_data",
    "files": [
        {
            "main_file_path": "tn/daily_metrics.csv",
            "delta_file_path": "druid-reports/Desktop-Consumption-Daily-Reports/desktop/tn/2020-01-24.csv",
        },
        {
            "main_file_path": "cbse/daily_metrics.csv",
            "delta_file_path": "druid-reports/Desktop-Consumption-Daily-Reports/desktop/cbse/2020-01-24.csv",
        }
    ],
    "merge_mode": "REPLACE",
    "rolling_file_age": "WEEK",
    "rolling_file_range": 1
}
```




### Overall Content consumption report
```
{
    "report_id": "overall_content_consumption.csv",
    "data_store_location": "/mount/portal_data",
    "files": [
        {
            "main_file_path": "tn/daily_metrics.csv",
            "delta_file_path": "druid-reports/Desktop-Consumption-Daily-Reports/desktop/tn/2020-01-24.csv",
        },
        {
            "main_file_path": "cbse/daily_metrics.csv",
            "delta_file_path": "druid-reports/Desktop-Consumption-Daily-Reports/desktop/cbse/2020-01-24.csv",
        }
    ],
    "merge_mode": "REPLACE",
    "rolling_file_age": "WEEK",
    "rolling_file_range": 1
}
```




### CMO Dashboard
```
{
    "report_id": "cmo_dashboard.csv",
    "data_store_location": "/mount/portal_data",
    "files": [
        {
            "main_file_path": "tn/daily_metrics.csv",
            "delta_file_path": "druid-reports/Desktop-Consumption-Daily-Reports/desktop/tn/2020-01-24.csv",
        },
        {
            "main_file_path": "cbse/daily_metrics.csv",
            "delta_file_path": "druid-reports/Desktop-Consumption-Daily-Reports/desktop/cbse/2020-01-24.csv",
        }
    ],
    "merge_mode": "REPLACE",
    "rolling_file_age": "WEEK",
    "rolling_file_range": 1
}
```




### PMO Dashboard
```
{
    "report_id": "pmo_dashboard.csv",
    "data_store_location": "/mount/portal_data",
    "files": [
        {
            "main_file_path": "tn/daily_metrics.csv",
            "delta_file_path": "druid-reports/Desktop-Consumption-Daily-Reports/desktop/tn/2020-01-24.csv",
        },
        {
            "main_file_path": "cbse/daily_metrics.csv",
            "delta_file_path": "druid-reports/Desktop-Consumption-Daily-Reports/desktop/cbse/2020-01-24.csv",
        }
    ],
    "merge_mode": "REPLACE",
    "rolling_file_age": "WEEK",
    "rolling_file_range": 1
}
```