# Base Example
let lookback = 7d;
ApiRequests
| where Timestamp >= ago(lookback)
| where HttpStatus >= 400
| extend Payload = parse_json(Properties)
| extend Region = tostring(Payload.region),
         LatencyMs = todouble(DurationMs),
         Severity = case(
             HttpStatus >= 500, "ServerError",
             HttpStatus == 429, "RateLimited",
             "ClientError"
         )
| summarize
    RequestCount = count(),
    MinLatencyMs = min(LatencyMs),
    MaxLatencyMs = max(LatencyMs),
    AvgLatencyMs = round(avg(LatencyMs), 2)
  by TimeBucket = bin(Timestamp, 1h), Region, Severity
| order by Region asc, Severity asc, TimeBucket asc
| extend
    CumulativeErrors = row_cumsum(RequestCount, Region != prev(Region) or Severity != prev(Severity)),
    PrevAvgLatencyMs = prev(AvgLatencyMs, 1, AvgLatencyMs)
| extend LatencyDeltaMs = round(AvgLatencyMs - PrevAvgLatencyMs, 2)
| project
    TimeBucket,
    Region,
    Severity,
    RequestCount,
    CumulativeErrors,
    MinLatencyMs,
    MaxLatencyMs,
    AvgLatencyMs,
    LatencyDeltaMs
| take 100

# Adhoc queries
.append stg_ordered_flat <| func_ordered_flat();

raw_ordered
| take 100
| where tostring(payload.op) in ("r", "c", "u", "d")

.delete table raw_ordered records <|
    raw_ordered
    | where tostring(payload.op) in ("r", "c", "u", "d")
    | where unixtime_milliseconds_todatetime(tolong(payload.after.LastModified)) < ago(336h)

stg_ordered_flat
| take 100
| where CDCOperation in ("r", "c", "u", "d")
| sort by LastModified desc 

-- stg_ordered_flat currently 47889
-- raw_ordered currently 47859

# Deployment
.disable materialized-view mv_ordered_latest

<-- unnecessary if operation is on materialized view and it was disabled
.cancel operation 88d820cd-0b79-40c3-8b98-cd7d99b53822 with (reason = "Hanging due to being active mv")

.rename materialized-view mv_ordered_latest to mv_ordered_latest_old

.rename materialized-view mv_ordered_latest_dev to mv_ordered_latest

.show operations 88d820cd-0b79-40c3-8b98-cd7d99b53822