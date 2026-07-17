Your task is to analyze the Apache access log located at:

/app/access.log

Generate a JSON file named:

/app/report.json

The JSON object must contain exactly these fields:

1. total_requests
   - Integer.
   - Total number of log entries.

2. unique_ips
   - Integer.
   - Number of distinct client IP addresses.

3. top_path
   - String.
   - The request path that appears most frequently in the log.

Do not write any additional files.

The output must be valid JSON.