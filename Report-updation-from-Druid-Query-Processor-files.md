
### Ashoc-scripts Reports Config
```
{
    "rid": "string", // Required. report name "daily_metrics", "district_weekly"
    "local": "string", // Required. local file path to store and process files
    "files": [ // Required. File list which has to be downloaded and processed
        {
            "result": "string", // Required. Result file's blob path
            "delta": "string", // Required. DQP's Processed Result file's blob path
        }
    ],
    "drop_based": [ // Optional. Column lists to identify the old data and remove if merge_mode is ADD
        "string" // Required. Column name
    ],
    "merge_mode": "string", // Required. mode of the report process. "REPLACE" | "ADD"
    "report_age": "string", // Report rollout period type. DAY, WEEK, MONTH, GEN_YEAR, ACADEMIC_YEAR
    "report_range": "int", // Report rollout period to keep  range
}
```