### Daily Metrics

```
{
    "id": "daily_metrics",
    "frequency": "DAY",
    "basePath": "/mount/portal_data",
    "rollup": Boolean,
    "rollupAge": "ACADEMIC_YEAR",
    "rollupCol": "Date",
    "rollupRange": 1,
    "merge": {
        "files": [
            {
                "report_path": "/tn/daily_metrics.csv",
                "delta_path": "2020-03-05/tn/daily_metrics.csv"
            }
        ],
        "dims": ["Date"]
    }
}
```


### ETB

```
{
    "id": "etb",
    "frequency": "WEEK",
    "basePath": "/mount/portal_data",
    "rollup": false,
    "merge": {
        "files": [
            {
                "report_path": "/tn/etb.csv",
                "delta_path": "2020-03-05/tn/etb.csv"
            }
        ]
    }
}
```


### DIALCode Exception

```
{
    "id": "dce",
    "frequency": "WEEK",
    "basePath": "/mount/portal_data",
    "rollup": false,
    "merge": {
        "files": [
            {
                "report_path": "/tn/dce.csv",
                "delta_path": "2020-03-05/tn/dce.csv"
            }
        ]
    }
}
```

### Content Consumption for Last 6 weeks

```
{
    "id": "content_consumption",
    "frequency": "WEEK",
    "basePath": "/mount/portal_data",
    "rollup": true,
    "rollupAge": "week",
    "rollupRange": 6,
    "merge": {
        "files": [
            {
                "report_path": "/tn/content_consumption.csv",
                "delta_path": "2020-03-05/tn/content_consumption.csv"
            }
        ],
        "dims": ["Last date of the week"]
    }
}
```


### Overall Content Consumption

```
{
    "id": "overall_content_consumption",
    "frequency": "WEEK",
    "basePath": "/mount/portal_data",
    "rollup": false,
    "merge": {
        "files": [
            {
                "report_path": "/tn/overall_content_consumption.csv",
                "delta_path": "2020-03-05/tn/overall_content_consumption.csv"
            }
        ]
    }
}
```


### ECG Of learning

```
{
    "id": "ecg_learning",
    "frequency": "HOUR",
    "basePath": "/mount/portal_data",
    "rollup": true,
    "rollupAge": "DAY",
    "rollupRange": 7,
    "merge": {
        "files": [
            {
                "report_path": "/tn/ecg_learning.csv",
                "delta_path": "2020-03-05/tn/ecg_learning.csv"
            }
        ],
        "dims": ["Timestamp"]
    }
}
```
