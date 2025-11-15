# keywords.ts Keywords

## SQL Keyword Categories

### Data Definition Language (DDL)
create, alter, drop, table, tables, column, columns, index, primary, foreign, references, rename, materialized, view

### Data Manipulation Language (DML)
select, insert, update, delete, upsert, truncate, from, where, group, order, limit, offset, distinct

### Data Query Language (DQL)
select, from, where, join, on, group, having, order, limit, offset

### Join Keywords
join, inner, outer, left, right, full, cross, natural, asof

### Set Operations
union, intersect, except

### Transaction Control
transaction, atomic, lock, unlock, txn, isolation, level

### Window Functions
over, partition, rows, range, preceding, following, unbounded, others

### Control Flow
if, then, else, when, case, end

### QuestDB-Specific
asof, sample, align, wal, squash, ilp, dedup, attach, detach, snapshot, vacuum, repair, pgwire, jwk

## Alphabetical Keywords

### A
account, accounts, add, align, all, alter, and, any, as, asc, asof, assume, attach, atomic

### B
backup, base, between, by

### C
cache, calendar, capacity, cascade, case, cast, cancel, column, columns, complete, copy, create, cross, current

### D
database, dedup, declare, default, delete, desc, details, detach, disable, distinct, drop

### E
else, enable, end, except, exclude, exists, exit, explain

### F
fill, first, for, foreign, following, from, full

### G
grant, group, groups

### H
header, http

### I
if, ignore, ilp, in, include, incremental, index, inner, insert, intersect, into, isolation

### J
join, jwk

### K
key, keys

### L
latest, left, level, limit, list, lock, lt

### M
materialized

### N
nan, natural, no, nocache, none, not, null, nulls

### O
observation, offset, on, only, or, order, others, outer, over, owned

### P
param, partition, partitions, password, permissions, pgwire, pivot, preceding, prepare, primary, public

### R
range, references, refresh, reindex, remove, rename, repair, respect, rest, resume, revoke, right, row, rows

### S
sample, select, set, service, show, snapshot, splice, squash, system

### T
table, tables, then, time, to, token, transaction, truncate, ttl, txn, type

### U
unbounded, union, unlock, unpivot, update, user, users, upsert

### V
vacuum, values, view

### W
wal, when, where, with, writer

### Z
zone

## Technical Terms

### Reserved Word
- **Description**: Keyword that cannot be used as identifier without quoting
- **Context**: All 170 keywords are reserved words in QuestDB SQL
- **Links**: [Identifier Validation](#identifier-validation)

### Case-Insensitive
- **Description**: Text comparison ignoring uppercase/lowercase
- **Context**: SQL keywords are case-insensitive in QuestDB
- **Links**: [Case Sensitivity](#case-sensitivity)

### Autocomplete
- **Description**: Feature suggesting code completions
- **Context**: Keywords used to power SQL editor autocomplete
- **Links**: [Autocomplete Provider](#autocomplete-provider)

### Syntax Highlighting
- **Description**: Visual code differentiation by color
- **Context**: Primary use case for keyword list
- **Links**: [Syntax Highlighting](#syntax-highlighting)

## Cross-References

- [index.ts_docs.md](./index.ts_docs.md) - Main entry point
- [functions.ts_docs.md](./functions.ts_docs.md) - SQL functions
- [dataTypes.ts_docs.md](./dataTypes.ts_docs.md) - Data types
- [constants.ts_docs.md](./constants.ts_docs.md) - Constants

## Statistics

- **Total Keywords**: 170
- **DDL Keywords**: ~25
- **DML Keywords**: ~15
- **QuestDB-Specific**: ~20
- **Standard SQL**: ~130
- **Average Length**: 6-8 characters
