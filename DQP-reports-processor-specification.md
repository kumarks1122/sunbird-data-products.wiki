
### DQP reports processor specification
```javascript
{
    "id": "string", // Required. report id ("daily_metrics", "district_weekly"...)
    "frequency": "string", // DAY/WEEK/MONTH
    "basePath": "string", // Required. local file path to store and process files
    "rollup": Boolean, // Required. true/false
    "rollupAge": "string", // Report rollout period type. DAY, WEEK, MONTH, GEN_YEAR, ACADEMIC_YEAR
    "rollupRange": "int", // Report rollout period to keep  range
    "rollupCol": "string", // Column for rollup 
    "merge": { // Required
        "files": [ // Required. File list which has to be downloaded and processed
            {
                "report_path": "string", // Required. Result file's blob path
                "delta_path": "string", // Required. DQP's Processed Result file's blob path
            }
        ],
        "dims": Array[String] // Dimensions on which the file is merged/updated
    }
}
```