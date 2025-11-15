# constants.ts Documentation

## File Metadata

- **File Path**: `src/constants.ts`
- **File Type**: TypeScript Module
- **Lines of Code**: 2
- **Size**: 33 bytes
- **Last Modified**: Part of commit 5de270ee9f06f3ac63fc8017671064d8d0c6aed6
- **Purpose**: Exports boolean constant literals supported by QuestDB SQL

## Original Source

```typescript
export default ["false", "true"]
```

## High-Level Overview

The `constants.ts` file is one of the smallest but most fundamental components of the `@questdb/sql-grammar` package. It defines the **boolean constant literals** that are recognized and supported by QuestDB's SQL engine.

### Purpose

This module serves several critical functions:

1. **Grammar Definition**: Defines the exact string representations of boolean values in QuestDB SQL
2. **Syntax Highlighting**: Enables text editors to highlight boolean constants correctly
3. **Autocomplete Support**: Provides boolean literal suggestions in SQL editors
4. **Validation**: Allows tools to verify that boolean literals are spelled correctly

### Design Philosophy

The file follows the principle of **explicit definition over assumption**. While it might seem obvious that SQL has boolean constants "true" and "false", explicitly defining them ensures:
- Consistency across all tools using this package
- Easy future extension if additional constants are added
- Clear documentation of what QuestDB supports
- Type-safe access to constant values

## Detailed Walkthrough

### The Constants Array

```typescript
export default ["false", "true"]
```

#### Array Structure
- **Type**: `string[]` (array of strings)
- **Length**: 2
- **Elements**: Exactly two boolean literal strings
- **Order**: Alphabetically sorted (`"false"` before `"true"`)

#### Element Analysis

##### 1. "false"
- **Position**: Index 0
- **Case**: Lowercase (SQL is case-insensitive, but lowercase is convention)
- **Type**: String literal representing boolean false
- **Usage**: Used in SQL statements like `SELECT * FROM table WHERE condition = false`

##### 2. "true"
- **Position**: Index 1
- **Case**: Lowercase (maintains consistency with "false")
- **Type**: String literal representing boolean true
- **Usage**: Used in SQL statements like `SELECT * FROM table WHERE active = true`

### Export Strategy

The file uses a **default export**:
```typescript
export default [...]
```

This means:
- The array can be imported with any name: `import constants from "./constants"`
- It's re-exported as a named export in `index.ts`
- Provides flexibility for consumers while maintaining clear semantics

## Usage Examples

### Basic Import and Usage

```javascript
// Import directly from source
import constants from "./constants"

console.log(constants)  // Output: ["false", "true"]
console.log(constants.length)  // Output: 2
```

### From Package

```javascript
// Import from published package
import { constants } from "@questdb/sql-grammar"

// Check if a token is a boolean constant
function isBooleanConstant(token) {
  return constants.includes(token.toLowerCase())
}

console.log(isBooleanConstant("TRUE"))   // true
console.log(isBooleanConstant("false"))  // true
console.log(isBooleanConstant("null"))   // false
```

### Syntax Highlighting

```javascript
import { constants } from "@questdb/sql-grammar"

function getTokenStyle(token) {
  if (constants.includes(token.toLowerCase())) {
    return { color: '#569cd6', fontWeight: 'bold' }  // Blue, bold for constants
  }
  return { color: '#d4d4d4' }  // Default color
}
```

### Monaco Editor Integration

```javascript
import { constants } from "@questdb/sql-grammar"

// Register completion items for boolean constants
monaco.languages.registerCompletionItemProvider('questdb-sql', {
  provideCompletionItems: (model, position) => {
    const suggestions = constants.map(constant => ({
      label: constant,
      kind: monaco.languages.CompletionItemKind.Constant,
      insertText: constant,
      documentation: `Boolean constant: ${constant}`,
      detail: 'QuestDB Boolean Constant'
    }))

    return { suggestions }
  }
})
```

### SQL Parser/Validator

```javascript
import { constants } from "@questdb/sql-grammar"

class SQLTokenizer {
  isConstant(token) {
    return constants.includes(token.toLowerCase())
  }

  tokenize(sql) {
    return sql.split(/\s+/).map(word => ({
      value: word,
      type: this.isConstant(word) ? 'CONSTANT' : 'IDENTIFIER'
    }))
  }
}

const tokenizer = new SQLTokenizer()
const tokens = tokenizer.tokenize("SELECT true FROM users WHERE active = false")
// Returns tokens with 'true' and 'false' marked as CONSTANT type
```

### Set-Based Lookup (Optimized)

```javascript
import { constants } from "@questdb/sql-grammar"

// Create a Set for O(1) lookup performance
const constantSet = new Set(constants.map(c => c.toLowerCase()))

function isBooleanConstant(token) {
  return constantSet.has(token.toLowerCase())
}

// Much faster for repeated lookups
for (let i = 0; i < 1000000; i++) {
  isBooleanConstant("true")  // O(1) instead of O(n)
}
```

## Performance Considerations

### Memory Usage
- **Array Size**: 2 elements × ~5 bytes/string = ~10 bytes
- **Overhead**: JavaScript array overhead ~24 bytes
- **Total**: ~34 bytes in memory
- **Impact**: Negligible - one of the smallest exports in the package

### Lookup Performance

#### Array.includes() - O(n)
```javascript
constants.includes("true")  // Linear search, but n=2 so effectively O(1)
```

#### Set-Based Lookup - O(1)
```javascript
const set = new Set(constants)
set.has("true")  // Hash-based lookup, true O(1)
```

**Recommendation**: For this specific case with only 2 elements, Array.includes() is sufficient. The overhead of creating a Set outweighs the benefit.

### Bundle Size Impact
- **Uncompressed**: 33 bytes
- **Gzipped**: ~50 bytes (compression adds overhead for tiny files)
- **Impact on Package**: <0.5% of total package size

## Security Notes

### No Security Concerns
This file is completely safe and has no security implications:
- ✅ Contains only static string literals
- ✅ No code execution
- ✅ No user input processing
- ✅ No file system access
- ✅ No network operations
- ✅ Safe for client and server use

### Data Integrity
- **Immutability**: While the array itself is mutable in JavaScript, it should be treated as immutable
- **Best Practice**: Consumers should not modify the exported array
- **Future Enhancement**: Could export as `Object.freeze(["false", "true"])` to enforce immutability

## Related Files

### Direct Dependencies
- None (this file has no imports)

### Dependents
- [`./index.ts`](./index.ts_docs.md) - Re-exports this module as named export `constants`

### Configuration Files
- [`../tsconfig.json`](../tsconfig.json_docs.md) - TypeScript compilation settings
- [`../package.json`](../package.json_docs.md) - Package metadata

## TypeScript Features

### Type Inference

TypeScript automatically infers the type:
```typescript
// Inferred type: string[]
export default ["false", "true"]
```

More precisely, TypeScript infers:
```typescript
// Precise inferred type
const constants: ("false" | "true")[]
```

### Generated Declaration File

After compilation, TypeScript generates `lib/constants.d.ts`:
```typescript
declare const constants: string[];
export default constants;
```

### Type-Safe Usage

```typescript
import constants from "./constants"

// TypeScript knows this is string[]
const first: string = constants[0]  // ✅ Type-safe

// TypeScript will error on invalid operations
const invalid: number = constants[0]  // ❌ Type error
```

## Comparison with SQL Standards

### SQL Standard Boolean Literals
According to SQL standards (SQL:1999 and later), boolean literals are:
- `TRUE`
- `FALSE`
- `UNKNOWN` (in three-valued logic)

### QuestDB Implementation
QuestDB supports:
- ✅ `true` / `TRUE` (case-insensitive)
- ✅ `false` / `FALSE` (case-insensitive)
- ❌ `UNKNOWN` (not included in this array, handled differently)

### Case Sensitivity
- **QuestDB SQL**: Case-insensitive (TRUE, True, true all work)
- **This Array**: Uses lowercase convention for consistency
- **Editor Integration**: Typically suggests lowercase but accepts any case

## Potential Extensions

While the current implementation is minimal and complete for its purpose, future versions might include:

### 1. Additional Constants
```typescript
export default [
  "false",
  "true",
  "null",      // NULL literal
  "unknown"    // SQL three-valued logic
]
```

### 2. Typed Constant Objects
```typescript
export default [
  { value: "false", type: "boolean", description: "Boolean false constant" },
  { value: "true", type: "boolean", description: "Boolean true constant" }
]
```

### 3. Categorized Constants
```typescript
export default {
  boolean: ["false", "true"],
  null: ["null"],
  special: ["nan", "infinity"]
}
```

### 4. With Metadata
```typescript
export default {
  values: ["false", "true"],
  type: "boolean",
  version: "1.0",
  lastUpdated: "2024-01-15"
}
```

## Testing

### Unit Tests

```javascript
// test/constants.test.js
import constants from "../src/constants"

describe("constants", () => {
  it("exports an array", () => {
    expect(Array.isArray(constants)).toBe(true)
  })

  it("contains exactly 2 elements", () => {
    expect(constants.length).toBe(2)
  })

  it("contains 'false' and 'true'", () => {
    expect(constants).toContain("false")
    expect(constants).toContain("true")
  })

  it("contains only lowercase strings", () => {
    constants.forEach(constant => {
      expect(constant).toBe(constant.toLowerCase())
    })
  })

  it("is sorted alphabetically", () => {
    const sorted = [...constants].sort()
    expect(constants).toEqual(sorted)
  })

  it("contains no duplicates", () => {
    const unique = [...new Set(constants)]
    expect(unique.length).toBe(constants.length)
  })
})
```

### Integration Tests

```javascript
import { constants } from "@questdb/sql-grammar"

describe("@questdb/sql-grammar constants integration", () => {
  it("can be used for case-insensitive matching", () => {
    function isBooleanConstant(token) {
      return constants.includes(token.toLowerCase())
    }

    expect(isBooleanConstant("TRUE")).toBe(true)
    expect(isBooleanConstant("False")).toBe(true)
    expect(isBooleanConstant("null")).toBe(false)
  })
})
```

## Build Output

### Compiled JavaScript (lib/constants.js)

After running `tsc`, the output is:
```javascript
"use strict";
Object.defineProperty(exports, "__esModule", { value: true });
exports.default = ["false", "true"];
```

### Source Map (lib/constants.js.map)

```json
{
  "version": 3,
  "file": "constants.js",
  "sourceRoot": "",
  "sources": ["../src/constants.ts"],
  "names": [],
  "mappings": ";;AAAA,kBAAe,CAAC,OAAO,EAAE,MAAM,CAAC,CAAA"
}
```

## Common Pitfalls and Solutions

### Pitfall 1: Modifying the Exported Array

```javascript
import { constants } from "@questdb/sql-grammar"

// ❌ DON'T: Modifying the exported array affects all consumers
constants.push("null")

// ✅ DO: Create a copy if you need to modify
const myConstants = [...constants, "null"]
```

### Pitfall 2: Case Sensitivity Issues

```javascript
// ❌ DON'T: Case-sensitive comparison
function isConstant(token) {
  return constants.includes(token)  // Won't match "TRUE" or "False"
}

// ✅ DO: Normalize case before comparison
function isConstant(token) {
  return constants.includes(token.toLowerCase())
}
```

### Pitfall 3: Assuming More Constants Exist

```javascript
// ❌ DON'T: Assume additional constants
if (constants.includes("null")) {  // Will be false!
  // This won't execute
}

// ✅ DO: Check what's actually available
console.log(constants)  // See what's actually there
```

## Version History and Changes

Based on the git history, this file has remained stable:
- **Initial version**: Contained boolean constants
- **Current version (1.2.4)**: Unchanged - still contains ["false", "true"]
- **Stability**: High - unlikely to change as boolean constants are fundamental

## Best Practices for Consumers

1. **Treat as Immutable**: Don't modify the exported array
   ```javascript
   const frozen = Object.freeze([...constants])
   ```

2. **Cache for Performance**: If checking many times, create a Set
   ```javascript
   const constantSet = new Set(constants)
   ```

3. **Case Normalization**: Always normalize case when comparing
   ```javascript
   constants.includes(token.toLowerCase())
   ```

4. **Version Pinning**: Pin package version in production
   ```json
   "@questdb/sql-grammar": "1.2.4"
   ```

## Summary

The `constants.ts` file is a minimal but essential component that:
- ✅ Defines boolean constant literals for QuestDB SQL
- ✅ Contains exactly two values: "false" and "true"
- ✅ Uses lowercase convention consistently
- ✅ Exports as default for flexibility
- ✅ Has zero dependencies and minimal size
- ✅ Provides foundation for syntax highlighting and autocomplete

Despite its simplicity (only 33 bytes!), this file plays a crucial role in ensuring consistent recognition and handling of boolean constants across all tools that work with QuestDB SQL.

**Related Files**: See [index.ts](./index.ts_docs.md) for how this module is exported to package consumers.
