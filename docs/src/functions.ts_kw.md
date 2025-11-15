# functions.ts Keywords

## Function Categories

### Aggregate Functions
count, count_distinct, sum, avg, min, max, first, last, ksum, nsum, stddev, stddev_pop, stddev_samp, var_pop, var_samp, variance, vwap, approx_percentile, string_agg

### String Functions (28)
concat, lcase, ucase, lower, upper, ltrim, rtrim, trim, length, len, left, right, substring, mid, replace, regexp_replace, split_part, format, lpad, rpad, strpos, position, starts_with, to_char, to_str, to_lowercase, to_uppercase, base64

### Math Functions (25)
abs, ceil, ceiling, floor, round, round_up, round_down, round_half_even, sqrt, power, log, ln, degrees, radians, sin, cos, tan, asin, acos, atan, atan2, cot, pi, matmul, transpose

### Date/Time Functions (29)
now, sysdate, systimestamp, timestamp_ceil, timestamp_floor, timestamp_sequence, timestamp_shuffle, to_timestamp, to_date, to_pg_date, to_timezone, to_utc, dateadd, datediff, date_trunc, extract, day, day_of_week, day_of_week_sunday_first, hour, minute, second, month, year, week_of_year, days_in_month, is_leap_year, millis, micros

### Random Functions (20)
rnd_bin, rnd_boolean, rnd_byte, rnd_char, rnd_date, rnd_double, rnd_float, rnd_geohash, rnd_int, rnd_ipv4, rnd_log, rnd_long, rnd_long256, rnd_short, rnd_str, rnd_symbol, rnd_timestamp, rnd_uuid4, rnd_varchar, long_sequence

### Window Functions
lag, lead, first_value, row_number, rank

### Conditional Functions
case, switch, coalesce, nullif, nvl, ifnull, isnull

### PostgreSQL Compatibility (40+)
All pg_* and pg_catalog.* functions

### System Functions
show, functions, keywords, tables, all_tables, permissions, memory_metrics, server_conf, dump_memory_usage, flush_query_cache

### QuestDB-Specific
long_sequence, timestamp_sequence, haversine_dist_deg, make_geohash, size_pretty

### Operators
<<, >>, <<=, >>=, and, or, not, between, in, like, ilike, within

## Technical Terms

### Aggregate Function
- **Description**: Function combining multiple rows into single value
- **Context**: count, sum, avg, min, max, etc.

### Window Function
- **Description**: Function operating on set of rows related to current row
- **Context**: lag, lead, first_value, row_number, rank

### Random Function
- **Description**: Function generating random/test data
- **Context**: 20+ rnd_* functions

### Time-Series Function
- **Description**: Functions for time-based operations
- **Context**: timestamp_floor, timestamp_ceil, timestamp_sequence

## Cross-References

- [index.ts_docs.md](./index.ts_docs.md)
- [keywords.ts_docs.md](./keywords.ts_docs.md)
- [dataTypes.ts_docs.md](./dataTypes.ts_docs.md)

## Statistics

- **Total Functions**: 239
- **Aggregate**: 19
- **String**: 28
- **Math**: 25
- **Date/Time**: 29
- **Random**: 20
- **Window**: 5
- **PostgreSQL**: 40+
- **System**: 15+
