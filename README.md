# CriblCoffee DevOps Dashboard Pack

A comprehensive Cribl Search pack for monitoring Point-of-Sale (POS) applications and web infrastructure. This pack provides pre-built queries, dashboards, and lookups for application performance monitoring, distributed tracing analysis, and security analytics.

## Overview

The CriblCoffee pack demonstrates real-world DevOps monitoring scenarios including:

- **Application Performance Monitoring** - Track latency, error rates, and throughput for microservices
- **Distributed Tracing** - Analyze OpenTelemetry spans across service boundaries
- **Security Analytics** - Monitor blocked requests, identify attackers, and track threat indicators
- **Infrastructure Observability** - Trace requests through HAProxy, WAF, and NGINX layers

## Requirements

Before using this pack, ensure you have:

- Cribl Search v4.0 or later
- Access to the following datasets (or similarly structured data):
  - `POS_OTEL` - OpenTelemetry trace and span data
  - `POSWeb` - POS application logs
  - `WebAppsLakeHouse` - Combined web infrastructure logs
  - `nginxweb` - NGINX access logs
  - `waf` - Web Application Firewall logs
  - `PostgresLake` - PostgreSQL database logs

## Pack Contents

### Dashboards (4)

| Dashboard | Description |
|-----------|-------------|
| **POS Dashboard** | Main monitoring dashboard showing requests, errors, latency, HTTP status distribution, and service-to-service calls |
| **Web Application Analytics** | Security-focused view of slow responses, blocked requests, and top offending IPs |
| **Latency by Request** | Deep-dive analysis tracing request latency through HAProxy → WAF → NGINX |
| **Generic Analytic Tool** | General web analytics including page response times and blocked request details |

### Saved Queries (27)

**POS Application Queries:**
- `POS_Requests` - Total request count
- `POS_Errors` - Total error count
- `POS_AVG_Latency` - Average latency in milliseconds
- `POS_Error_Rate_Over_Time` - Error rate percentage over 5-minute intervals
- `POS_Top_Paths` - Top 10 HTTP paths accessed
- `POS_Recent_Error_Logs` - Last 20 error logs with details
- `Top_Endpoints_` - Top 10 HTTP routes from telemetry
- `Response_Times_Over_Time` - Average and P95 response times
- `HTTP_Status_Classes` - Distribution by HTTP status code class
- `Service_to_Service_Calls` - HTTP client calls with URL and status
- `Error_spans` - Error count by service (HTTP 4xx+ or trace errors)
- `Latency_over_time` - Root span average latency over 5-minute bins
- `Business_Events` - Count of business event types
- `Log_Volume_by_Type_` - Log volume distribution by type
- `Logs_by_Service` / `POS_Logs_by_Service` - Log count by service

**Security Queries:**
- `Find_env_files` - Detect attempts to access .env files (enriched with KnownIPs lookup)
- `Postgres_Accessed` - Identify access from suspicious IP addresses

**Tracing Queries:**
- `Duration_calculation_for_root_spans` - Root span latency statistics by service
- `Latency over time` - Advanced OTEL span duration calculations

### Lookups (3)

| Lookup | Description | Size |
|--------|-------------|------|
| **KnownIPs** | IP threat classification (internal, pen tester) | 5 entries |
| **ipinfo_lite2** | MaxMind GeoIP database for IP enrichment | 117,006 records |
| **service_names_port_numbers** | Standard port-to-service name mapping | 1,433 entries |

## Installation

1. Download or clone this pack to your Cribl Search instance
2. Navigate to **Settings > Packs** in Cribl Search
3. Click **Add Pack** and select this pack directory
4. Verify the pack appears in your pack list

## Usage

### POS Dashboard

The main dashboard provides a comprehensive view of your POS application:

1. Navigate to **Dashboards** and select **POS Dashboard**
2. Adjust the time range as needed (default: 3 hours)
3. Key metrics displayed:
   - Request/Error counters at the top
   - HTTP status distribution pie chart
   - Latency trends over time
   - Service-to-service communication patterns
   - Recent error logs for troubleshooting

### Security Monitoring

Use the Web Application Analytics dashboard to:

1. Identify slow response times and their sources
2. View top blocked IP addresses (potential attackers)
3. Drill down into specific requests via the Latency dashboard
4. Cross-reference IPs against the KnownIPs lookup

### Investigating Latency Issues

1. From any dashboard, click on a request to get its `x_request_id`
2. Open the **Latency by Request** dashboard
3. Enter the request ID to see latency breakdown:
   - Total process time with color-coded thresholds
   - WAF processing time
   - NGINX processing time
   - Full request details

## Data Schema

### Expected Fields for POS_OTEL Dataset

```
_time              - Event timestamp
trace.trace_id     - Distributed trace identifier
trace.spans[]      - Array of span objects
  .name            - Span operation name
  .kind            - Span kind (server, client, etc.)
  .duration_ms     - Span duration in milliseconds
  .status.code     - Span status code
  .attributes      - Key-value attributes
http.status_code   - HTTP response status
http.route         - HTTP endpoint path
service.name       - Service identifier
```

### Expected Fields for Web Infrastructure

```
x_request_id       - Unique request identifier
cip                - Client IP address
status             - HTTP status code
path               - Request path
haproxy_time       - HAProxy processing time
waf_time           - WAF processing time
nginx_time         - NGINX processing time
action             - WAF action (allow/block)
```

## Customization

### Modifying Queries

Saved queries can be edited to match your data schema:

1. Navigate to **Search > Saved Queries**
2. Select the query to modify
3. Update field names and dataset references as needed
4. Save and test your changes

### Adding IP Classifications

To extend the KnownIPs lookup:

1. Edit `data/lookups/KnownIPs.csv`
2. Add entries in format: `ip_address,classification`
3. Classifications used: `internal`, `pen tester`, or custom values

## Release Notes

### Version 0.0.2
- Added POS Dashboard with comprehensive application monitoring
- Added Web Application Analytics dashboard for security insights
- Added Latency by Request dashboard for deep-dive analysis
- Included 27 saved queries for common monitoring scenarios
- Added GeoIP and threat intelligence lookups

### Version 0.0.1
- Initial pack structure

## Contributing

To contribute to this pack:

1. Fork the repository
2. Create a feature branch
3. Make your changes and test thoroughly
4. Submit a pull request with a clear description

## Contact

For questions, issues, or feature requests:

- Aaron Zamora - azamora@cribl.io
- Chris Breshears - cbreshears@cribl.io

## License

Copyright Cribl, Inc. All rights reserved.
# criblcoffee-searchpack
