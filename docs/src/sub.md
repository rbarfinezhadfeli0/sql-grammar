# src/ Directory - Consolidated Keywords

This document consolidates all keywords from the source files in the `src/` directory.

## A

### API
- **Source**: [index.ts](./index.ts_kw.md)
- **Description**: Application Programming Interface - public interface exposed by this module
- **Related**: Public API, Export, Module

### Array
- **Source**: [index.ts](./index.ts_kw.md), [constants.ts](./constants.ts_kw.md), [keywords.ts](./keywords.ts_kw.md), [dataTypes.ts](./dataTypes.ts_kw.md), [functions.ts](./functions.ts_kw.md)
- **Description**: JavaScript array data structure containing string elements
- **Related**: String Array, Data Structure

### Autocomplete
- **Source**: [index.ts](./index.ts_kw.md), [keywords.ts](./keywords.ts_kw.md), [dataTypes.ts](./dataTypes.ts_kw.md), [functions.ts](./functions.ts_kw.md)
- **Description**: Feature suggesting code completions in text editors
- **Related**: IntelliSense, Monaco Editor

### Aggregate Function
- **Source**: [functions.ts](./functions.ts_kw.md)
- **Description**: Function combining multiple rows into single value
- **Examples**: count, sum, avg, min, max

## B

### Barrel Export Pattern
- **Source**: [index.ts](./index.ts_kw.md)
- **Description**: Design pattern re-exporting items from multiple child modules
- **Related**: Facade Pattern, Module Pattern

### Boolean
- **Source**: [constants.ts](./constants.ts_kw.md), [dataTypes.ts](./dataTypes.ts_kw.md)
- **Description**: Data type with two values: true or false
- **Values**: "false", "true"

## C

### Case-Insensitive
- **Source**: [constants.ts](./constants.ts_kw.md), [keywords.ts](./keywords.ts_kw.md)
- **Description**: Text comparison ignoring uppercase/lowercase differences
- **Context**: SQL keywords and constants are case-insensitive in QuestDB

### Constants
- **Source**: [index.ts](./index.ts_kw.md), [constants.ts](./constants.ts_kw.md)
- **Description**: Boolean constant literals supported by QuestDB
- **Values**: ["false", "true"]

## D

### Data Types
- **Source**: [index.ts](./index.ts_kw.md), [dataTypes.ts](./dataTypes.ts_kw.md)
- **Description**: SQL data types supported by QuestDB (20 types)
- **Categories**: Numeric, String, Temporal, Specialized

### DDL (Data Definition Language)
- **Source**: [keywords.ts](./keywords.ts_kw.md)
- **Keywords**: create, alter, drop, table, column, index, primary, foreign

### DML (Data Manipulation Language)
- **Source**: [keywords.ts](./keywords.ts_kw.md)
- **Keywords**: select, insert, update, delete, upsert, truncate

### Default Export
- **Source**: [index.ts](./index.ts_kw.md), [constants.ts](./constants.ts_kw.md)
- **Description**: Primary export from module using 'export default' syntax

## E

### ES6 Modules
- **Source**: [index.ts](./index.ts_kw.md)
- **Description**: Modern JavaScript module system using import/export syntax

### Export
- **Source**: [index.ts](./index.ts_kw.md), [constants.ts](./constants.ts_kw.md)
- **Description**: Making values available to other modules

## F

### False
- **Source**: [constants.ts](./constants.ts_kw.md)
- **Description**: Boolean constant representing logical false value

### Functions
- **Source**: [index.ts](./index.ts_kw.md), [functions.ts](./functions.ts_kw.md)
- **Description**: SQL functions and operators (239 total)
- **Categories**: Aggregate, String, Math, Date/Time, Random, Window, Conditional, PostgreSQL, System

## G

### Geohash
- **Source**: [dataTypes.ts](./dataTypes.ts_kw.md)
- **Description**: Geospatial hash encoding for location data (QuestDB-specific)

### Grammar
- **Source**: [index.ts](./index.ts_kw.md), [constants.ts](./constants.ts_kw.md)
- **Description**: Formal rules defining SQL syntax

## I

### Immutability
- **Source**: [constants.ts](./constants.ts_kw.md)
- **Description**: Property of data that cannot be changed after creation

### Import
- **Source**: [index.ts](./index.ts_kw.md)
- **Description**: Using values from other modules

### IntelliSense
- **Source**: [index.ts](./index.ts_kw.md)
- **Description**: Code completion/suggestion feature

## K

### Keywords
- **Source**: [index.ts](./index.ts_kw.md), [keywords.ts](./keywords.ts_kw.md)
- **Description**: SQL reserved words (170 total)
- **Categories**: DDL, DML, DQL, Joins, Set Operations, QuestDB-Specific

## L

### Literal
- **Source**: [constants.ts](./constants.ts_kw.md)
- **Description**: Fixed value written directly in code

## M

### Monaco Editor
- **Source**: [index.ts](./index.ts_kw.md)
- **Description**: Code editor powering VS Code
- **Usage**: Common integration target for this package

### Module
- **Source**: [index.ts](./index.ts_kw.md)
- **Description**: Self-contained unit of code with own scope

## N

### Named Export
- **Source**: [index.ts](./index.ts_kw.md)
- **Description**: Export with specific name (vs default export)

### NPM
- **Source**: [index.ts](./index.ts_kw.md)
- **Description**: Node Package Manager - JavaScript package registry

## O

### Operators
- **Source**: [functions.ts](./functions.ts_kw.md)
- **Description**: SQL operators
- **Examples**: <<, >>, <<=, >>=, and, or, not, between, in, like, ilike

## P

### PostgreSQL Compatibility
- **Source**: [functions.ts](./functions.ts_kw.md)
- **Description**: 40+ pg_* and pg_catalog.* functions
- **Purpose**: Tool compatibility with PostgreSQL-expecting applications

### Public API
- **Source**: [index.ts](./index.ts_kw.md)
- **Description**: Publicly accessible interface of module

## Q

### QuestDB
- **Source**: [index.ts](./index.ts_kw.md), [dataTypes.ts](./dataTypes.ts_kw.md), [keywords.ts](./keywords.ts_kw.md)
- **Description**: Time-series database with SQL support
- **Specific Features**: asof joins, timestamp types, symbol type, WAL, sample by

## R

### Random Functions
- **Source**: [functions.ts](./functions.ts_kw.md)
- **Description**: 20+ rnd_* functions for generating test data
- **Examples**: rnd_int, rnd_double, rnd_uuid4, rnd_timestamp

### Re-export
- **Source**: [index.ts](./index.ts_kw.md)
- **Description**: Importing from one module and immediately exporting it

### Reserved Word
- **Source**: [keywords.ts](./keywords.ts_kw.md)
- **Description**: Keyword that cannot be used as identifier without quoting

## S

### SQL
- **Source**: [index.ts](./index.ts_kw.md), [constants.ts](./constants.ts_kw.md), [keywords.ts](./keywords.ts_kw.md), [dataTypes.ts](./dataTypes.ts_kw.md)
- **Description**: Structured Query Language for databases

### String Array
- **Source**: [index.ts](./index.ts_kw.md), [constants.ts](./constants.ts_kw.md)
- **Description**: Array containing string values

### Symbol
- **Source**: [dataTypes.ts](./dataTypes.ts_kw.md)
- **Description**: QuestDB-specific interned string type for low-cardinality data
- **Use Case**: Sensor names, tags, categories - repeated string values

### Syntax Highlighting
- **Source**: [index.ts](./index.ts_kw.md), [constants.ts](./constants.ts_kw.md), [keywords.ts](./keywords.ts_kw.md)
- **Description**: Visual differentiation of code elements by color/style

## T

### Time-Series Function
- **Source**: [functions.ts](./functions.ts_kw.md)
- **Description**: Functions for time-based operations
- **Examples**: timestamp_floor, timestamp_ceil, timestamp_sequence, sample by

### Timestamp
- **Source**: [dataTypes.ts](./dataTypes.ts_kw.md)
- **Description**: Microsecond-precision temporal type (primary QuestDB time-series type)

### Tree Shaking
- **Source**: [index.ts](./index.ts_kw.md)
- **Description**: Elimination of unused code from final bundle

### True
- **Source**: [constants.ts](./constants.ts_kw.md)
- **Description**: Boolean constant representing logical true value

### TypeScript
- **Source**: [index.ts](./index.ts_kw.md), [constants.ts](./constants.ts_kw.md)
- **Description**: Typed superset of JavaScript

### Type Inference
- **Source**: [index.ts](./index.ts_kw.md), [constants.ts](./constants.ts_kw.md)
- **Description**: Automatic type detection by TypeScript compiler

## V

### Validation
- **Source**: [index.ts](./index.ts_kw.md)
- **Description**: Checking if data meets certain criteria

## W

### Window Function
- **Source**: [functions.ts](./functions.ts_kw.md)
- **Description**: Function operating on set of rows related to current row
- **Examples**: lag, lead, first_value, row_number, rank

## Statistics

- **Total Unique Keywords**: ~100+
- **Source Files**: 5
- **Main Categories**: TypeScript/JavaScript (30%), SQL/Database (40%), QuestDB-Specific (20%), General Programming (10%)
- **Most Referenced**: Array, Export, SQL, TypeScript, QuestDB

## Cross-References

- [index.ts Keywords](./index.ts_kw.md)
- [constants.ts Keywords](./constants.ts_kw.md)
- [dataTypes.ts Keywords](./dataTypes.ts_kw.md)
- [functions.ts Keywords](./functions.ts_kw.md)
- [keywords.ts Keywords](./keywords.ts_kw.md)
