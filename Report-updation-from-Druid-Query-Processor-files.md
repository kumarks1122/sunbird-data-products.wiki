
### Ashoc-scripts Reports Config
```
{
    "report_id": "string", // Required. report name "daily_metrics", "district_weekly"
    "data_store_location": "string", // Required. local file path to store and process files
    "files": [ // Required. File list which has to be downloaded and processed
        {
            "main_file_path": "string", // Required. Result file's blob path
            "delta_file_path": "string", // Required. DQP's Processed Result file's blob path
        }
    ],
    "drop_old_based": [ // Optional. Column lists to identify the old data and remove if merge_mode is ADD
        "string" // Required. Column name
    ],
    "merge_mode": "string", // Required. mode of the report process. "REPLACE" | "ADD"
    "rolling_file_age": "string", // Report rollout period type. DAY, WEEK, MONTH, GEN_YEAR, ACADEMIC_YEAR
    "rolling_file_range": "int", // Report rollout period to keep  range
}
```