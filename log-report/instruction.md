There is an Apache-style access log at `/app/access.log`. Write a JSON report to `/app/report.json` that summarizes the traffic.

Success criteria:

1. `/app/report.json` exists, is valid JSON, and contains exactly these top-level keys: `total_requests`, `unique_ips`, and `top_path`.
2. `total_requests` is the total number of non-empty log lines in `/app/access.log`.
3. `unique_ips` is the number of distinct client IP addresses in `/app/access.log`.
4. `top_path` is the request path with the highest request count in `/app/access.log`.
