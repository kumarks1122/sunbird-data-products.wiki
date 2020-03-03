
### DQP reports processor specification
```javascript
{
    "rid": "string", // Required. report id ("daily_metrics", "district_weekly"...)
    "context": {
        "download_path": "string", // Required. local file path to store and process files
        "mode": "string", // Required. mode of the report process. "REPLACE" | "ADD"
        "report_age": "string", // Report rollout period type. DAY, WEEK, MONTH, GEN_YEAR, ACADEMIC_YEAR
        "report_range": "int", // Report rollout period to keep  range
    },
    "merge": { // Required
        "files": [ // Required. File list which has to be downloaded and processed
            {
                "report_path": "string", // Required. Result file's blob path
                "delta_path": "string", // Required. DQP's Processed Result file's blob path
            }
        ],
        "report_cols": [ // Required. Column list that will be added to the report
            "string"
        ],
        "merge_cols": [ // Optional. Column lists to identify the old data and remove if merge_mode is ADD
            "string" // Required. Column name
        ]
    }
}
```