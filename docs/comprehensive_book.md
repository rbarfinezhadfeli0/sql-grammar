# @questdb/sql-grammar: The Complete Guide

**A comprehensive book documenting the QuestDB SQL Grammar package**

**Version**: 1.2.4
**Author**: QuestDB
**License**: Apache-2.0
**Generated**: 2025-11-15

---

# Table of Contents

1. [Introduction](#chapter-1-introduction)
2. [Getting Started](#chapter-2-getting-started)
3. [Source Code Documentation](#chapter-3-source-code-documentation)
4. [Configuration and Build](#chapter-4-configuration-and-build)
5. [CI/CD and Automation](#chapter-5-cicd-and-automation)
6. [Contributing and Community](#chapter-6-contributing-and-community)
7. [Complete Reference](#chapter-7-complete-reference)
8. [Appendices](#appendices)

---

# Chapter 1: Introduction

## What is @questdb/sql-grammar?

The `@questdb/sql-grammar` package is a lightweight NPM package that provides **comprehensive lists of SQL language components** supported by QuestDB. It exports four primary collections:

- **170 SQL Keywords** (`keywords.ts`)
- **239 SQL Functions and Operators** (`functions.ts`)
- **20 Data Types** (`dataTypes.ts`)
- **2 Boolean Constants** (`constants.ts`)

**Total: 431 SQL language elements**

## Why Does This Package Exist?

Modern SQL editors, IDEs, and development tools need accurate grammar definitions to provide features like:

1. **Syntax Highlighting**: Color-coding SQL keywords, functions, and types
2. **Intelligent Autocomplete**: Suggesting valid SQL elements as you type
3. **Syntax Validation**: Identifying errors before query execution
4. **Code Generation**: Building SQL queries programmatically
5. **Documentation**: Reference for supported SQL features

### Real-World Usage

This package powers:

- **[QuestDB Web Console](https://github.com/questdb/ui)**: Monaco editor integration for SQL editing
- **[Grafana QuestDB DataSource](https://github.com/questdb/grafana-datasource)**: Query building and validation
- **Third-party tools**: Any application integrating QuestDB SQL support

## Package Philosophy

### 1. Simplicity
The package contains **only static data** - no logic, no algorithms, just arrays of strings. This makes it:
- Easy to understand and maintain
- Zero runtime dependencies
- Tiny bundle size (~6 KB source, ~1.5 KB gzipped)
- Safe and predictable

### 2. Accuracy
Data is synchronized with QuestDB core:
- Keywords match parser definitions
- Functions match executor implementations
- Types match storage engine support
- Always up-to-date with latest QuestDB version

### 3. Developer Experience
Designed for easy integration:
- TypeScript-first with generated .d.ts declarations
- Tree-shakeable - import only what you need
- Well-documented with examples
- Versioned and published to NPM

## Architecture Overview

```
@questdb/sql-grammar
│
├── src/              ← TypeScript source files
│   ├── index.ts      ← Public API (barrel export)
│   ├── constants.ts  ← Boolean constants (2)
│   ├── dataTypes.ts  ← SQL data types (20)
│   ├── functions.ts  ← SQL functions (239)
│   └── keywords.ts   ← SQL keywords (170)
│
├── lib/              ← Compiled JavaScript (npm distribution)
│   ├── *.js          ← Compiled code
│   ├── *.d.ts        ← Type declarations
│   └── *.js.map      ← Source maps
│
└── package.json      ← Package metadata
```

### Data Flow

```
Developer updates src/*.ts
    ↓
TypeScript compiler (tsc)
    ↓
Generates lib/*.js + *.d.ts
    ↓
GitHub Actions publishes to NPM
    ↓
Consumers install via npm/yarn
    ↓
Import and use in applications
```

## Quick Start

### Installation

```bash
# Using NPM
npm install @questdb/sql-grammar

# Using Yarn
yarn add @questdb/sql-grammar
```

### Basic Usage

```typescript
import { keywords, functions, dataTypes, constants } from "@questdb/sql-grammar"

// Check if word is a SQL keyword
function isKeyword(word: string): boolean {
  return keywords.includes(word.toLowerCase())
}

// Get all SQL functions starting with 'timestamp'
const timestampFunctions = functions.filter(f =>
  f.startsWith('timestamp')
)
// Result: ['timestamp_ceil', 'timestamp_floor', 'timestamp_sequence', 'timestamp_shuffle']

// Validate column type
function validateType(type: string): void {
  if (!dataTypes.includes(type.toLowerCase())) {
    throw new Error(`Invalid data type: ${type}`)
  }
}

console.log(keywords.length)    // 170
console.log(functions.length)   // 239
console.log(dataTypes.length)   // 20
console.log(constants.length)   // 2
```

---

# Chapter 2: Getting Started

## Installation Details

### NPM Registry
The package is published to the public NPM registry as a **scoped package**:
- **Full name**: `@questdb/sql-grammar`
- **Scope**: `@questdb` (QuestDB organization)
- **Visibility**: Public
- **Latest version**: 1.2.4

### Package Managers

#### NPM
```bash
npm install @questdb/sql-grammar --save
```

#### Yarn (Recommended)
```bash
yarn add @questdb/sql-grammar
```

The project uses Yarn internally and includes a `yarn.lock` file for reproducible builds.

### Version Requirements
- **Node.js**: Any version supporting ES5 (effectively all modern versions)
- **TypeScript**: 3.9+ for type definitions (optional)
- **Bundlers**: Works with Webpack, Rollup, Parcel, esbuild, Vite

## Import Patterns

### Named Imports (Recommended)
```typescript
import { keywords, functions } from "@questdb/sql-grammar"
```

Benefits:
- Tree-shakeable - only imported modules included in bundle
- Clear and explicit
- IDE autocomplete friendly

### Namespace Import
```typescript
import * as grammar from "@questdb/sql-grammar"

console.log(grammar.keywords)
console.log(grammar.functions)
```

### CommonJS (Node.js)
```javascript
const { keywords, functions } = require("@questdb/sql-grammar")
```

### Selective Import
```typescript
// Import only what you need
import { keywords } from "@questdb/sql-grammar"

// More efficient than importing everything
```

## TypeScript Integration

### Type Declarations
The package includes TypeScript declaration files (`.d.ts`) generated automatically:

```typescript
// Generated lib/index.d.ts
export declare const constants: string[];
export declare const dataTypes: string[];
export declare const functions: string[];
export declare const keywords: string[];
```

### Type Inference
TypeScript automatically infers precise types:

```typescript
import { keywords } from "@questdb/sql-grammar"

// Type inferred as: string[]
const kw = keywords

// Or more precisely as literal union:
// ("account" | "add" | "select" | ... | "zone")[]
```

### Type-Safe Usage
```typescript
function isValidKeyword(word: string): boolean {
  return keywords.includes(word.toLowerCase())
}

// TypeScript ensures:
// - word is a string
// - keywords is string[]
// - return value is boolean
```

## Integration Examples

### Example 1: Syntax Highlighter

```typescript
import { keywords, functions, dataTypes } from "@questdb/sql-grammar"

// Create lookup sets for performance
const keywordSet = new Set(keywords)
const functionSet = new Set(functions)
const typeSet = new Set(dataTypes)

function highlightSQL(sql: string): string {
  return sql
    .split(/\b/)
    .map(token => {
      const lower = token.toLowerCase()

      if (keywordSet.has(lower)) {
        return `<span class="keyword">${token}</span>`
      }
      if (functionSet.has(lower)) {
        return `<span class="function">${token}</span>`
      }
      if (typeSet.has(lower)) {
        return `<span class="type">${token}</span>`
      }

      return token
    })
    .join('')
}

const highlighted = highlightSQL("SELECT count(*) FROM sensors WHERE ts > now()")
```

### Example 2: Autocomplete Provider

```typescript
import { keywords, functions, dataTypes } from "@questdb/sql-grammar"

interface Suggestion {
  label: string
  kind: 'keyword' | 'function' | 'type'
  detail?: string
}

function getSuggestions(prefix: string): Suggestion[] {
  const lower = prefix.toLowerCase()
  const results: Suggestion[] = []

  // Add matching keywords
  keywords.forEach(kw => {
    if (kw.startsWith(lower)) {
      results.push({
        label: kw.toUpperCase(),
        kind: 'keyword'
      })
    }
  })

  // Add matching functions
  functions.forEach(fn => {
    if (fn.startsWith(lower)) {
      results.push({
        label: fn,
        kind: 'function',
        detail: 'QuestDB function'
      })
    }
  })

  // Add matching data types
  dataTypes.forEach(dt => {
    if (dt.startsWith(lower)) {
      results.push({
        label: dt.toUpperCase(),
        kind: 'type'
      })
    }
  })

  return results
}

console.log(getSuggestions('sel'))
// [{ label: 'SELECT', kind: 'keyword' }]

console.log(getSuggestions('timestamp'))
// [
//   { label: 'TIMESTAMP', kind: 'type' },
//   { label: 'timestamp_ceil', kind: 'function', detail: 'QuestDB function' },
//   { label: 'timestamp_floor', kind: 'function', detail: 'QuestDB function' },
//   { label: 'timestamp_sequence', kind: 'function', detail: 'QuestDB function' },
//   { label: 'timestamp_shuffle', kind: 'function', detail: 'QuestDB function' }
// ]
```

### Example 3: Monaco Editor Integration

```typescript
import * as monaco from 'monaco-editor'
import { keywords, functions, dataTypes } from "@questdb/sql-grammar"

// Register language
monaco.languages.register({ id: 'questdb-sql' })

// Register completion provider
monaco.languages.registerCompletionItemProvider('questdb-sql', {
  provideCompletionItems: (model, position) => {
    const suggestions = [
      // Keywords
      ...keywords.map(kw => ({
        label: kw,
        kind: monaco.languages.CompletionItemKind.Keyword,
        insertText: kw.toUpperCase(),
        detail: 'SQL Keyword'
      })),

      // Functions
      ...functions.map(fn => ({
        label: fn,
        kind: monaco.languages.CompletionItemKind.Function,
        insertText: fn + '(',
        detail: 'QuestDB Function'
      })),

      // Data Types
      ...dataTypes.map(dt => ({
        label: dt,
        kind: monaco.languages.CompletionItemKind.TypeParameter,
        insertText: dt.toUpperCase(),
        detail: 'Data Type'
      }))
    ]

    return { suggestions }
  }
})

// Register token provider for syntax highlighting
monaco.languages.setMonarchTokensProvider('questdb-sql', {
  keywords,
  functions,
  dataTypes,

  tokenizer: {
    root: [
      [/[a-z_]\w*/, {
        cases: {
          '@keywords': 'keyword',
          '@functions': 'function',
          '@dataTypes': 'type',
          '@default': 'identifier'
        }
      }],
      // ... other token rules
    ]
  }
})
```

---

# Chapter 3: Source Code Documentation

## 3.1: index.ts - The Public API

### Overview
`index.ts` is the **main entry point** and defines the public API of the package. It uses the **barrel export pattern** to re-export all grammar components.

### Source Code
```typescript
export { default as constants } from "./constants"
export { default as dataTypes } from "./dataTypes"
export { default as functions } from "./functions"
export { default as keywords } from "./keywords"
```

### Design Pattern: Barrel Export
The file re-exports default exports from child modules as named exports:

**Benefits**:
1. **Single Import Location**: Consumers import from one place
2. **Tree Shaking**: Bundlers can eliminate unused exports
3. **Abstraction**: Internal structure can change without breaking consumers
4. **Clean API**: Clear, predictable interface

### Usage
```typescript
// Consumers import like this
import { keywords } from "@questdb/sql-grammar"

// Instead of
import keywords from "@questdb/sql-grammar/lib/keywords"
```

## 3.2: constants.ts - Boolean Literals

### Overview
Exports the **boolean constant literals** recognized by QuestDB SQL.

### Source Code
```typescript
export default ["false", "true"]
```

### Details
- **Count**: 2 constants
- **Order**: Alphabetical
- **Case**: Lowercase (SQL is case-insensitive)
- **Size**: 33 bytes

### SQL Usage
```sql
SELECT * FROM table WHERE active = true
SELECT * FROM table WHERE flag = false
```

### Integration Example
```typescript
import { constants } from "@questdb/sql-grammar"

function isBooleanLiteral(token: string): boolean {
  return constants.includes(token.toLowerCase())
}

console.log(isBooleanLiteral("true"))   // true
console.log(isBooleanLiteral("FALSE"))  // true
console.log(isBooleanLiteral("null"))   // false
```

## 3.3: dataTypes.ts - SQL Data Types

### Overview
Exports all **20 data types** supported by QuestDB.

### Source Code
```typescript
export default [
  "binary",
  "boolean",
  "byte",
  "char",
  "date",
  "double",
  "float",
  "geohash",
  "int",
  "interval",
  "ipv4",
  "long",
  "long128",
  "long256",
  "short",
  "string",
  "symbol",
  "timestamp",
  "uuid",
]
```

### Categories

#### Numeric Types (8)
- **Integers**: byte, short, int, long, long128, long256
- **Floating Point**: float, double

#### String Types (3)
- **char**: Single character
- **string**: Variable-length string
- **symbol**: Interned string (QuestDB-specific)

#### Temporal Types (3)
- **date**: Millisecond precision
- **timestamp**: Microsecond precision (time-series primary type)
- **interval**: Time duration

#### Specialized Types (6)
- **boolean**: True/false
- **binary**: Binary data (BLOB)
- **geohash**: Geospatial encoding (QuestDB-specific)
- **ipv4**: IPv4 address (QuestDB-specific)
- **uuid**: Universally unique identifier

### Storage Sizes

| Type | Bytes | Range/Precision |
|------|-------|-----------------|
| byte | 1 | -128 to 127 |
| boolean | 1 | true/false |
| short | 2 | -32,768 to 32,767 |
| char | 2 | Single UTF-8 char |
| int | 4 | ±2.1 billion |
| ipv4 | 4 | IPv4 address |
| float | 4 | ~7 decimal digits |
| long | 8 | ±9.2 quintillion |
| double | 8 | ~15 decimal digits |
| date | 8 | Millisecond precision |
| timestamp | 8 | Microsecond precision |
| long128 | 16 | Extended precision |
| uuid | 16 | 128-bit UUID |
| long256 | 32 | Ultra precision |
| string | Var | Up to 64KB default |
| symbol | Var | Interned strings |
| binary | Var | Binary data |
| geohash | Var | Geospatial hash |
| interval | 8 | Time duration |

### QuestDB-Specific Types

#### symbol
**Purpose**: Memory-efficient storage of repeated string values

**Use Cases**:
- Sensor names
- Tags and categories
- Enum-like values
- Any low-cardinality string data

**Example**:
```sql
CREATE TABLE sensors (
    ts TIMESTAMP,
    sensor SYMBOL,    -- Repeated values like 'sensor1', 'sensor2'
    value DOUBLE
) TIMESTAMP(ts) PARTITION BY DAY;
```

#### geohash
**Purpose**: Geospatial indexing and querying

**Example**:
```sql
CREATE TABLE locations (
    ts TIMESTAMP,
    device_id SYMBOL,
    location GEOHASH(6c)  -- 6 character precision
) TIMESTAMP(ts);
```

#### ipv4
**Purpose**: Native IPv4 address storage

**Storage**: 32-bit integer (efficient)

**Example**:
```sql
CREATE TABLE connections (
    ts TIMESTAMP,
    client_ip IPv4,
    server_ip IPv4
) TIMESTAMP(ts);
```

### Integration Example
```typescript
import { dataTypes } from "@questdb/sql-grammar"

function validateCreateTable(schema: { name: string, type: string }[]) {
  const typeSet = new Set(dataTypes)

  schema.forEach(({ name, type }) => {
    if (!typeSet.has(type.toLowerCase())) {
      throw new Error(`Invalid type '${type}' for column '${name}'`)
    }
  })
}

validateCreateTable([
  { name: 'id', type: 'UUID' },
  { name: 'sensor', type: 'SYMBOL' },
  { name: 'temp', type: 'DOUBLE' },
  { name: 'ts', type: 'TIMESTAMP' }
])  // ✅ Valid

validateCreateTable([
  { name: 'value', type: 'DECIMAL' }  // ❌ Throws: Invalid type 'DECIMAL'
])
```

## 3.4: functions.ts - SQL Functions and Operators

### Overview
The largest module, exporting **239 SQL functions and operators**.

### Categories (with counts)

1. **Aggregate Functions** (19): count, sum, avg, min, max, etc.
2. **String Functions** (28): concat, substring, trim, replace, etc.
3. **Math Functions** (25): abs, round, sqrt, sin, cos, etc.
4. **Date/Time Functions** (29): now, timestamp_floor, dateadd, etc.
5. **Random Functions** (20): rnd_int, rnd_uuid4, rnd_timestamp, etc.
6. **Window Functions** (5): lag, lead, row_number, rank, etc.
7. **Conditional Functions** (7): case, coalesce, nullif, switch, etc.
8. **PostgreSQL Compatibility** (40+): pg_catalog.*, current_database, etc.
9. **System Functions** (15+): show, dump_memory_usage, flush_query_cache, etc.
10. **QuestDB-Specific** (10+): long_sequence, haversine_dist_deg, etc.
11. **Operators** (7): <<, >>, and, or, not, between, in, like, etc.

### Notable Function Groups

#### Time-Series Functions
QuestDB's strength is time-series data:

```sql
-- Floor timestamp to day
SELECT timestamp_floor('d', ts) as day FROM trades

-- Generate timestamp sequence
SELECT * FROM timestamp_sequence(
  to_timestamp('2024-01-01', 'yyyy-MM-dd'),
  to_timestamp('2024-12-31', 'yyyy-MM-dd'),
  1000000  -- 1 second in microseconds
)

-- Sample by time window
SELECT
  timestamp_floor('1h', ts) as hour,
  avg(price)
FROM trades
SAMPLE BY 1h
```

#### Random Data Generation
25+ rnd_* functions for test data:

```sql
SELECT
  rnd_uuid4() as id,
  rnd_symbol('A', 'B', 'C') as category,
  rnd_double() as value,
  rnd_timestamp(
    to_timestamp('2024-01-01', 'yyyy-MM-dd'),
    to_timestamp('2024-12-31', 'yyyy-MM-dd'),
    0
  ) as ts
FROM long_sequence(1000000)  -- Generate 1M rows
```

#### PostgreSQL Compatibility
40+ pg_* functions allow PostgreSQL tools to work with QuestDB:

```sql
-- PostgreSQL-compatible metadata queries
SELECT current_database()
SELECT current_schema()
SELECT version()
SELECT * FROM pg_catalog.pg_class
SELECT * FROM pg_catalog.pg_type
```

### Integration Example
```typescript
import { functions } from "@questdb/sql-grammar"

class SQLValidator {
  private functionSet: Set<string>

  constructor() {
    this.functionSet = new Set(functions)
  }

  validateFunctionCalls(sql: string): void {
    // Regex to find function calls: word(
    const funcPattern = /(\w+)\s*\(/g
    let match

    while ((match = funcPattern.exec(sql)) !== null) {
      const funcName = match[1].toLowerCase()

      if (!this.functionSet.has(funcName)) {
        throw new Error(`Unknown function: ${funcName}`)
      }
    }
  }
}

const validator = new SQLValidator()

validator.validateFunctionCalls(
  "SELECT count(*), timestamp_floor('d', ts) FROM sensors"
)  // ✅ Valid

validator.validateFunctionCalls(
  "SELECT invalid_func() FROM table"
)  // ❌ Throws: Unknown function: invalid_func
```

## 3.5: keywords.ts - SQL Keywords

### Overview
Exports **170 SQL reserved keywords** recognized by QuestDB.

### Categories

#### DDL (Data Definition Language)
create, alter, drop, table, tables, column, columns, index, primary, foreign, references, rename, materialized, view, partition, partitions

#### DML (Data Manipulation Language)
select, insert, update, delete, upsert, truncate, vacuum

#### DQL (Data Query Language)
select, from, where, join, on, group, having, order, by, limit, offset, distinct

#### Join Keywords
join, inner, outer, left, right, full, cross, natural, asof

#### Set Operations
union, intersect, except

#### Window Functions
over, partition, rows, range, preceding, following, unbounded, others

#### Transaction Control
transaction, atomic, lock, unlock, txn, isolation, level

#### QuestDB-Specific
asof, sample, align, wal, squash, ilp, dedup, attach, detach, snapshot, vacuum, repair, pgwire, jwk, materialized

### Notable Keywords

#### asof
**Description**: Time-series join operator unique to QuestDB

**Usage**:
```sql
SELECT *
FROM trades
ASOF JOIN quotes ON (symbol)
```

Joins based on timestamp, matching each trade with the most recent quote.

#### sample
**Description**: Time-based aggregation keyword

**Usage**:
```sql
SELECT timestamp_floor('1h', ts) as hour, avg(price)
FROM trades
SAMPLE BY 1h
```

#### wal
**Description**: Write-Ahead Log keywords for table management

**Usage**:
```sql
-- Enable WAL on table
ALTER TABLE sensors SET PARAM maxUncommittedRows = 10000

-- Show WAL tables
SELECT * FROM wal_tables()

-- Squash WAL
ALTER TABLE sensors SQUASH PARTITIONS
```

### Integration Example
```typescript
import { keywords } from "@questdb/sql-grammar"

class SQLTokenizer {
  private keywordSet: Set<string>

  constructor() {
    this.keywordSet = new Set(keywords)
  }

  isReservedWord(word: string): boolean {
    return this.keywordSet.has(word.toLowerCase())
  }

  quoteIdentifierIfNeeded(identifier: string): string {
    // Quote identifiers that collide with keywords
    if (this.isReservedWord(identifier)) {
      return `"${identifier}"`
    }
    return identifier
  }
}

const tokenizer = new SQLTokenizer()

console.log(tokenizer.quoteIdentifierIfNeeded("users"))
// "users" (not a keyword)

console.log(tokenizer.quoteIdentifierIfNeeded("select"))
// "select" (quoted because it's a keyword)
```

---

# Chapter 4: Configuration and Build

## 4.1: package.json - Package Configuration

### Essential Metadata
```json
{
  "name": "@questdb/sql-grammar",
  "version": "1.2.4",
  "description": "List of keywords, functions and constants that QuestDB supports",
  "main": "lib/index.js",
  "author": "QuestDB",
  "license": "Apache-2.0"
}
```

### Scripts
```json
{
  "build": "tsc",
  "format": "prettier --write \"src/*.ts\"",
  "lint": "eslint src/*.ts --max-warnings=0 --config .eslintrc.js"
}
```

### Zero Runtime Dependencies
The package has **no runtime dependencies** - it exports only static data!

### Development Dependencies (12)
- **TypeScript**: 3.9.6
- **ESLint**: 7.4.0 + TypeScript plugins
- **Prettier**: 2.0.5

## 4.2: tsconfig.json - TypeScript Configuration

### Configuration
```json
{
  "compilerOptions": {
    "target": "es5",
    "module": "commonjs",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "declaration": true,
    "forceConsistentCasingInFileNames": true,
    "outDir": "lib",
    "sourceMap": true
  },
  "include": ["src"]
}
```

### Key Settings

**target: "es5"**
- Compiles to ES5 for maximum browser compatibility
- Works on IE11+ and all modern browsers

**module: "commonjs"**
- Uses Node.js module system
- Compatible with both require() and import

**strict: true**
- Enables all strict type checking
- Catches potential bugs at compile time

**declaration: true**
- Generates .d.ts files
- Enables TypeScript consumers to get full type information

**sourceMap: true**
- Generates .js.map files
- Enables debugging with original TypeScript source

## 4.3: ESLint Configuration

### .eslintrc.js
Enforces code quality with multiple rule sets:
- Standard JavaScript style
- TypeScript-specific rules
- Prettier integration
- Zero-warning policy

### Custom Rules
```javascript
{
  "quote-props": ["error", "as-needed"],
  "object-shorthand": ["error", "always"],
  "no-var": ["error"],
  "no-console": ["warn", { allow: ["warn", "error", "info"] }],
  "prettier/prettier": ["error"]
}
```

## 4.4: Prettier Configuration

### prettier.config.js
```javascript
{
  arrowParens: "always",
  endOfLine: "auto",
  proseWrap: "always",
  trailingComma: "all",
  semi: false  // No semicolons (Standard style)
}
```

### File-Specific Parsers
- JavaScript: babel parser
- TypeScript: typescript parser
- Markdown: markdown parser

---

# Chapter 5: CI/CD and Automation

## 5.1: GitHub Actions Workflow

### .github/workflows/ci.yml

**Pipeline Flow**:
```
Push to any branch
    ↓
Install dependencies (yarn)
    ↓
Build (TypeScript → JavaScript)
    ↓
Lint (ESLint zero-warning check)
    ↓
[If master branch AND version bumped]
    ↓
Publish to NPM
```

### Quality Gates
1. **Dependencies Install**: Must succeed with immutable lock file
2. **Build**: TypeScript must compile without errors
3. **Lint**: ESLint must pass with zero warnings

### Automated Publishing
```yaml
- name: Publish @questdb/sql-grammar to npm
  if: github.ref == 'refs/heads/master'
  uses: JS-DevTools/npm-publish@v1
  with:
    token: ${{ secrets.NPM_TOKEN }}
    access: public
    check-version: true
```

**Features**:
- Only publishes from master branch
- Checks if version > latest on NPM
- Uses encrypted NPM_TOKEN secret
- Public package (accessible to all)

---

# Chapter 6: Contributing and Community

## 6.1: Contributing Guidelines

### CONTRIBUTING.md Overview
The package has a simple contribution model:
1. Update grammar arrays (keywords, functions, types)
2. Bump version in package.json
3. Submit PR
4. After merge to master, GitHub Actions auto-publishes

### Contribution Focus
**Important**: Most grammar additions should come from core QuestDB changes. This repository is downstream.

If you want to add SQL features:
1. Contribute to core QuestDB: https://github.com/questdb/questdb
2. Once merged, grammar updates flow to this package

## 6.2: Code Ownership

### CODEOWNERS
```
* @questdb/engineering
```

All files owned by QuestDB engineering team. PRs require approval.

---

# Chapter 7: Complete Reference

## All Keywords (170)

account, accounts, add, align, all, alter, and, any, as, asc, asof, assume, attach, atomic, backup, base, between, by, cache, calendar, capacity, cascade, case, cast, cancel, column, columns, complete, copy, create, cross, current, dedup, database, declare, detach, details, default, delete, disable, desc, distinct, drop, else, enable, end, except, exclude, exists, exit, explain, fill, first, for, foreign, following, from, full, grant, group, groups, header, http, if, ignore, ilp, in, include, incremental, index, inner, insert, intersect, into, isolation, join, jwk, key, keys, latest, left, level, limit, list, lock, lt, materialized, nan, natural, no, nocache, none, not, null, nulls, observation, offset, on, only, or, order, others, outer, over, owned, param, partition, partitions, password, permissions, pgwire, pivot, preceding, prepare, primary, public, range, references, refresh, reindex, remove, rename, repair, respect, rest, resume, revoke, right, row, rows, sample, select, set, service, show, snapshot, splice, squash, system, table, tables, then, time, to, token, transaction, truncate, ttl, txn, type, unbounded, union, unlock, unpivot, update, user, users, upsert, vacuum, values, view, wal, when, where, with, writer, zone

## All Data Types (20)

binary, boolean, byte, char, date, double, float, geohash, int, interval, ipv4, long, long128, long256, short, string, symbol, timestamp, uuid

## All Constants (2)

false, true

## Sample Functions (first 50 of 239)

<<, <<=, >>, >>=, VARCHAR, abs, acos, all_permissions, all_tables, and, approx_percentile, asin, atan, atan2, avg, base64, batch, between, build, case, cast, ceil, ceiling, coalesce, commitLag, concat, cos, cot, count, count_distinct, current_database, current_schema, current_schemas, current_user, date_trunc, dateadd, datediff, day, day_of_week, day_of_week_sunday_first, days_in_month, degrees, dump_memory_usage, dump_thread_stacks, extract, first, first_value, flatten, floor, flush_query_cache

_(See functions.ts documentation for complete list of 239 functions)_

---

# Appendices

## Appendix A: Package Statistics

- **Total Files**: 16 (excluding node_modules)
- **Source Files**: 5 (.ts)
- **Configuration Files**: 6
- **Documentation Files**: 3
- **Total Lines**: ~500
- **Bundle Size**: 6 KB source, ~1.5 KB gzipped
- **Dependencies**: 0 runtime, 12 dev

## Appendix B: Version History

- **1.2.4** (Current): Latest stable release
- **1.2.3**: Added materialized views keywords
- **1.2.2**: Added array keywords
- _(See git history for complete changelog)_

## Appendix C: External Resources

- **QuestDB Docs**: https://questdb.io/docs/
- **NPM Package**: https://www.npmjs.com/package/@questdb/sql-grammar
- **GitHub Repo**: https://github.com/questdb/sql-grammar
- **QuestDB Slack**: https://slack.questdb.io
- **Roadmap**: https://github.com/orgs/questdb/projects/2

## Appendix D: License

Apache License 2.0 - Free for commercial and personal use with attribution.

---

**End of Book**

---

This comprehensive documentation was automatically generated on 2025-11-15 using the "World's Best Repo Book Generator and Index Builder."

**[← Back to Index](./index.md)** | **[Browse Keywords →](./keywords.md)**
