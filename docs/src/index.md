# src/ Directory Index

## Directory Overview

**Path**: `src/`
**Purpose**: TypeScript source files for @questdb/sql-grammar package
**Files**: 5 TypeScript modules

## Files in this Directory

### [index.ts](./index.ts_docs.md)
- **Type**: TypeScript Module - Main Entry Point
- **Size**: 202 bytes
- **Purpose**: Re-exports all grammar components (constants, dataTypes, functions, keywords)
- **Lines**: 5
- **Exports**: 4 named exports

### [constants.ts](./constants.ts_docs.md)
- **Type**: TypeScript Module - Data
- **Size**: 33 bytes
- **Purpose**: Boolean constants ("false", "true")
- **Lines**: 2
- **Exports**: 1 default export (2 constants)

### [dataTypes.ts](./dataTypes.ts_docs.md)
- **Type**: TypeScript Module - Data
- **Size**: 239 bytes
- **Purpose**: SQL data types supported by QuestDB
- **Lines**: 22
- **Exports**: 1 default export (20 data types)

### [functions.ts](./functions.ts_docs.md)
- **Type**: TypeScript Module - Data
- **Size**: 3.8 KB
- **Purpose**: SQL functions and operators supported by QuestDB
- **Lines**: 240
- **Exports**: 1 default export (239 functions/operators)

### [keywords.ts](./keywords.ts_docs.md)
- **Type**: TypeScript Module - Data
- **Size**: 2.0 KB
- **Purpose**: SQL keywords recognized by QuestDB
- **Lines**: 171
- **Exports**: 1 default export (170 keywords)

## Directory Structure

```
src/
├── index.ts          (Main entry point)
├── constants.ts      (Boolean constants)
├── dataTypes.ts      (SQL data types)
├── functions.ts      (SQL functions)
└── keywords.ts       (SQL keywords)
```

## Module Relationships

```
index.ts (Public API)
    ├─→ constants.ts   (exports as "constants")
    ├─→ dataTypes.ts   (exports as "dataTypes")
    ├─→ functions.ts   (exports as "functions")
    └─→ keywords.ts    (exports as "keywords")
```

## Build Output

When compiled with TypeScript, generates:
```
lib/
├── index.js + index.d.ts + index.js.map
├── constants.js + constants.d.ts + constants.js.map
├── dataTypes.js + dataTypes.d.ts + dataTypes.js.map
├── functions.js + functions.d.ts + functions.js.map
└── keywords.js + keywords.d.ts + keywords.js.map
```

## Quick Statistics

- **Total Files**: 5
- **Total Lines**: 440
- **Total Size**: ~6.3 KB
- **Total Exports**: 432 items (2 constants + 20 data types + 239 functions + 170 keywords + 1 main module)
- **Dependencies**: Zero (all modules are self-contained data arrays)

## Navigation

- [← Back to Repository Root](../index.md)
- [View All Keywords](./sub.md)
- [Folder Documentation](./doc.md)
