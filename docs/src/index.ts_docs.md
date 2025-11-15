# index.ts Documentation

## File Metadata

- **File Path**: `src/index.ts`
- **File Type**: TypeScript Module
- **Lines of Code**: 5
- **Size**: 202 bytes
- **Last Modified**: Part of commit 5de270ee9f06f3ac63fc8017671064d8d0c6aed6
- **Purpose**: Main entry point and public API for the @questdb/sql-grammar package

## Original Source

```typescript
export { default as constants } from "./constants"
export { default as dataTypes } from "./dataTypes"
export { default as functions } from "./functions"
export { default as keywords } from "./keywords"
```

## High-Level Overview

The `index.ts` file serves as the **main entry point** for the `@questdb/sql-grammar` NPM package. It acts as a facade module that re-exports all the SQL grammar components from their respective source files. This file follows the **barrel export pattern**, providing a clean, unified public API for consumers of the package.

### Key Responsibilities

1. **Aggregation**: Combines all grammar components (constants, dataTypes, functions, keywords) into a single importable module
2. **Public API Definition**: Defines what is publicly accessible from the package
3. **Abstraction**: Hides internal file structure from package consumers
4. **Simplification**: Allows users to import all components from a single location

### Architecture Pattern

This file implements the **Barrel Export Pattern**, which is a common TypeScript/JavaScript pattern where:
- Multiple modules are re-exported from a single file
- Consumers can import from one location instead of many
- Internal structure can change without affecting consumers

## Detailed Walkthrough

### Export Statements

#### 1. Constants Export
```typescript
export { default as constants } from "./constants"
```
- **Purpose**: Exports boolean constants supported by QuestDB SQL
- **Source Module**: `./constants.ts`
- **Export Type**: Default export re-exported as named export
- **Content**: Array containing `["false", "true"]`
- **Use Case**: Used for syntax highlighting and autocomplete of boolean literals

#### 2. Data Types Export
```typescript
export { default as dataTypes } from "./dataTypes"
```
- **Purpose**: Exports all SQL data types supported by QuestDB
- **Source Module**: `./dataTypes.ts`
- **Export Type**: Default export re-exported as named export
- **Content**: Array of 20 data type identifiers (e.g., "binary", "boolean", "timestamp", "uuid")
- **Use Case**: Used for type validation, syntax highlighting, and IDE autocomplete

#### 3. Functions Export
```typescript
export { default as functions } from "./functions"
```
- **Purpose**: Exports all SQL functions and operators supported by QuestDB
- **Source Module**: `./functions.ts`
- **Export Type**: Default export re-exported as named export
- **Content**: Array of 239 function names (e.g., "abs", "concat", "count", "timestamp_floor")
- **Use Case**: Powers function autocomplete in SQL editors and validates function names

#### 4. Keywords Export
```typescript
export { default as keywords } from "./keywords"
```
- **Purpose**: Exports all SQL keywords recognized by QuestDB
- **Source Module**: `./keywords.ts`
- **Export Type**: Default export re-exported as named export
- **Content**: Array of 170 SQL keywords (e.g., "select", "from", "where", "join")
- **Use Case**: Enables keyword highlighting and SQL grammar validation

## Usage Examples

### Basic Import and Usage

```javascript
// Import all components
import { dataTypes, functions, keywords, constants } from "@questdb/sql-grammar"

// Use in Monaco editor for autocomplete
const allSuggestions = [
  ...keywords.map(kw => ({ label: kw, kind: 'keyword' })),
  ...functions.map(fn => ({ label: fn, kind: 'function' })),
  ...dataTypes.map(dt => ({ label: dt, kind: 'type' }))
]
```

### Selective Import

```javascript
// Import only what you need
import { keywords } from "@questdb/sql-grammar"

// Use for syntax validation
function isKeyword(word) {
  return keywords.includes(word.toLowerCase())
}
```

### Integration with Code Editors

```javascript
// Example: Monaco Editor integration
import { keywords, functions, dataTypes } from "@questdb/sql-grammar"

monaco.languages.registerCompletionItemProvider('questdb-sql', {
  provideCompletionItems: () => {
    return {
      suggestions: [
        ...keywords.map(keyword => ({
          label: keyword,
          kind: monaco.languages.CompletionItemKind.Keyword,
          insertText: keyword
        })),
        ...functions.map(fn => ({
          label: fn,
          kind: monaco.languages.CompletionItemKind.Function,
          insertText: fn
        }))
      ]
    }
  }
})
```

### Runtime Validation

```javascript
import { functions, keywords } from "@questdb/sql-grammar"

function validateSQLToken(token, type) {
  switch(type) {
    case 'keyword':
      return keywords.includes(token.toLowerCase())
    case 'function':
      return functions.includes(token.toLowerCase())
    default:
      return false
  }
}
```

## Performance Considerations

### Load Time
- **Import Cost**: Very low - only loads string arrays into memory
- **Bundle Size**: Minimal - arrays are highly compressible
- **Tree Shaking**: Fully compatible - unused exports can be eliminated by bundlers

### Memory Usage
- **Constants**: ~30 bytes (2 strings)
- **Data Types**: ~200 bytes (20 strings)
- **Keywords**: ~2 KB (170 strings)
- **Functions**: ~4 KB (239 strings)
- **Total**: ~6.5 KB uncompressed in memory

### Optimization Opportunities
1. **Lazy Loading**: Exports could be lazy-loaded if bundle size is critical
2. **Code Splitting**: Individual modules can be imported separately if needed
3. **Minification**: String arrays compress very well with gzip/brotli

## Security Notes

### No Security Concerns
This file contains only static string arrays and has no security implications:
- ✅ No user input processing
- ✅ No file system access
- ✅ No network operations
- ✅ No code execution
- ✅ No sensitive data

### Safe for Client-Side Use
- Safe to expose to browsers
- Safe to include in public bundles
- No secrets or credentials
- No injection vulnerabilities

## Related Files

### Direct Dependencies
- [`./constants.ts`](./constants.ts_docs.md) - Boolean constant definitions
- [`./dataTypes.ts`](./dataTypes.ts_docs.md) - SQL data type identifiers
- [`./functions.ts`](./functions.ts_docs.md) - SQL function and operator names
- [`./keywords.ts`](./keywords.ts_docs.md) - SQL keyword definitions

### Configuration Files
- [`../package.json`](../package.json_docs.md) - Specifies this file's compiled output as package entry point
- [`../tsconfig.json`](../tsconfig.json_docs.md) - TypeScript compilation configuration

### Build Output
- `lib/index.js` - Compiled JavaScript output (generated, not in source control)
- `lib/index.d.ts` - TypeScript declaration file (generated)

## TypeScript Features Used

### ES6 Module Syntax
```typescript
export { default as name } from "module"
```
This syntax:
- Re-exports a default export as a named export
- Provides better tree-shaking support
- Creates a cleaner API surface

### Type Inference
While not explicitly typed, TypeScript infers:
```typescript
// Type is inferred as: string[]
export { default as keywords } from "./keywords"
```

## Build and Compilation

### TypeScript Compilation
```bash
# Compiles to lib/index.js
tsc
```

### Output Structure
```
lib/
├── index.js          # Compiled JavaScript
├── index.d.ts        # Type declarations
└── index.js.map      # Source map
```

### Declaration File Generation
TypeScript generates type declarations:
```typescript
// lib/index.d.ts (generated)
declare const constants: string[];
declare const dataTypes: string[];
declare const functions: string[];
declare const keywords: string[];
export { constants, dataTypes, functions, keywords };
```

## Testing

### How to Test This Module

```javascript
// test/index.test.js
import { constants, dataTypes, functions, keywords } from "../src/index"

describe("@questdb/sql-grammar", () => {
  it("exports constants array", () => {
    expect(Array.isArray(constants)).toBe(true)
    expect(constants.length).toBeGreaterThan(0)
  })

  it("exports dataTypes array", () => {
    expect(Array.isArray(dataTypes)).toBe(true)
    expect(dataTypes).toContain("timestamp")
  })

  it("exports functions array", () => {
    expect(Array.isArray(functions)).toBe(true)
    expect(functions).toContain("count")
  })

  it("exports keywords array", () => {
    expect(Array.isArray(keywords)).toBe(true)
    expect(keywords).toContain("select")
  })
})
```

### Manual Testing
```bash
# Build the package
npm run build

# Test in Node REPL
node
> const { keywords } = require('./lib/index.js')
> console.log(keywords.length)
170
```

## Common Use Cases

### 1. Syntax Highlighting
Used by code editors to highlight QuestDB SQL syntax:
```javascript
import { keywords, functions } from "@questdb/sql-grammar"

function getTokenType(token) {
  if (keywords.includes(token)) return 'keyword'
  if (functions.includes(token)) return 'function'
  return 'identifier'
}
```

### 2. Autocomplete/IntelliSense
Powers intelligent code completion:
```javascript
import { keywords, functions, dataTypes } from "@questdb/sql-grammar"

function getSuggestions(prefix) {
  return [...keywords, ...functions, ...dataTypes]
    .filter(item => item.startsWith(prefix.toLowerCase()))
}
```

### 3. SQL Validation
Validates SQL syntax:
```javascript
import { keywords } from "@questdb/sql-grammar"

function validateKeyword(word) {
  return keywords.includes(word.toLowerCase())
}
```

### 4. Documentation Generation
Generates SQL reference documentation:
```javascript
import { functions, dataTypes } from "@questdb/sql-grammar"

function generateDocs() {
  return {
    functions: functions.sort(),
    dataTypes: dataTypes.sort()
  }
}
```

## Version History

- **1.2.4** (Current): Latest version with materialized views keywords
- **1.2.3**: Added materialized views support
- **1.2.2**: Added array keywords
- Earlier versions: See [package.json](../package.json_docs.md) and git history

## Package Distribution

### NPM Package Structure
```
@questdb/sql-grammar/
├── lib/
│   ├── index.js       ← Entry point (built from this file)
│   ├── index.d.ts     ← Type definitions
│   ├── constants.js
│   ├── dataTypes.js
│   ├── functions.js
│   └── keywords.js
└── package.json
```

### Import from NPM
```javascript
// After: npm install @questdb/sql-grammar
import { keywords, functions } from "@questdb/sql-grammar"
```

## Best Practices

### For Package Consumers
1. **Import Only What You Need**: Enables better tree-shaking
   ```javascript
   // Good
   import { keywords } from "@questdb/sql-grammar"

   // Less optimal (imports everything)
   import * as grammar from "@questdb/sql-grammar"
   ```

2. **Cache Arrays**: The arrays are immutable, cache them if used frequently
   ```javascript
   const keywordSet = new Set(keywords) // O(1) lookups
   ```

3. **Version Pinning**: Pin to specific versions in production
   ```json
   {
     "dependencies": {
       "@questdb/sql-grammar": "1.2.4"
     }
   }
   ```

### For Package Maintainers
1. **Maintain Backward Compatibility**: Only add, never remove items
2. **Keep Arrays Sorted**: Makes diffs cleaner and items easier to find
3. **Update All Modules Together**: When adding new SQL features, update all relevant arrays

## Troubleshooting

### Common Issues

#### Issue: Import fails with "Cannot find module"
```
Error: Cannot find module '@questdb/sql-grammar'
```
**Solution**: Install the package first
```bash
npm install @questdb/sql-grammar
```

#### Issue: TypeScript type errors
```
TS2307: Cannot find module '@questdb/sql-grammar' or its corresponding type declarations
```
**Solution**: The package includes TypeScript declarations. Ensure TypeScript can find them:
```json
// tsconfig.json
{
  "compilerOptions": {
    "moduleResolution": "node"
  }
}
```

#### Issue: Empty arrays after import
**Solution**: Ensure you're importing from the built package, not source:
```javascript
// Correct
import { keywords } from "@questdb/sql-grammar"

// Wrong (only works in development)
import { keywords } from "@questdb/sql-grammar/src/index"
```

## Future Enhancements

Potential improvements for this module:
1. **Categorization**: Group keywords by category (DDL, DML, DQL)
2. **Metadata**: Add descriptions and examples for each item
3. **TypeScript Enums**: Provide enum-based exports for type safety
4. **Versioned APIs**: Support multiple QuestDB versions
5. **Validation Utilities**: Helper functions for common validation tasks

## Summary

The `index.ts` file is a simple but critical component that:
- ✅ Provides a clean, unified API for the package
- ✅ Re-exports all SQL grammar components
- ✅ Enables tree-shaking and optimal bundling
- ✅ Follows TypeScript and JavaScript best practices
- ✅ Serves as the foundation for QuestDB syntax highlighting and autocomplete features

**Next Steps**: See individual component documentation for details on each exported module.
