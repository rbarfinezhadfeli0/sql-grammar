# constants.ts Keywords

## B

### Boolean
- **Description**: Data type with two possible values: true or false
- **Context**: This file exports boolean constant literals
- **Links**: [High-Level Overview](#high-level-overview), [Element Analysis](#element-analysis)

## C

### Constant
- **Description**: Fixed value that doesn't change during execution
- **Context**: File exports boolean constants "false" and "true"
- **Links**: [The Constants Array](#the-constants-array)

### Case-insensitive
- **Description**: Text comparison that ignores uppercase/lowercase differences
- **Context**: QuestDB SQL treats boolean constants as case-insensitive
- **Links**: [Case Sensitivity](#case-sensitivity), [Common Pitfalls](#pitfall-2-case-sensitivity-issues)

## D

### Default Export
- **Description**: Primary export from module using 'export default' syntax
- **Context**: This file uses default export for the constants array
- **Links**: [Export Strategy](#export-strategy)

## E

### Export
- **Description**: Making values available to other modules
- **Context**: File exports array of boolean constant strings
- **Links**: [Original Source](#original-source)

## F

### False
- **Description**: Boolean constant representing logical false value
- **Context**: First element in constants array (index 0)
- **Links**: [Element Analysis - "false"](#1-false)

## G

### Grammar
- **Description**: Formal rules defining language syntax
- **Context**: This file defines part of QuestDB SQL grammar
- **Links**: [Purpose](#purpose)

## I

### Immutability
- **Description**: Property of data that cannot be changed after creation
- **Context**: Exported array should be treated as immutable
- **Links**: [Data Integrity](#data-integrity), [Best Practices](#best-practices-for-consumers)

## L

### Literal
- **Description**: Fixed value written directly in code
- **Context**: "false" and "true" are boolean literals
- **Links**: [Purpose](#purpose), [Comparison with SQL Standards](#comparison-with-sql-standards)

## S

### SQL
- **Description**: Structured Query Language for databases
- **Context**: This file defines SQL boolean constants for QuestDB
- **Links**: [High-Level Overview](#high-level-overview)

### String Array
- **Description**: JavaScript array containing string values
- **Context**: Constants exported as array of two strings
- **Links**: [Array Structure](#array-structure)

### Syntax Highlighting
- **Description**: Visual differentiation of code elements
- **Context**: Primary use case for these constant definitions
- **Links**: [Usage Examples - Syntax Highlighting](#syntax-highlighting)

## T

### True
- **Description**: Boolean constant representing logical true value
- **Context**: Second element in constants array (index 1)
- **Links**: [Element Analysis - "true"](#2-true)

### TypeScript
- **Description**: Typed superset of JavaScript
- **Context**: This file is written in TypeScript
- **Links**: [TypeScript Features](#typescript-features)

### Type Inference
- **Description**: Automatic type detection by TypeScript compiler
- **Context**: TypeScript infers type as string[] or ("false" | "true")[]
- **Links**: [Type Inference](#type-inference)

## Technical Terms

### Array.includes()
- **Description**: Method to check if array contains a value
- **Context**: Used for checking if token is a boolean constant
- **Links**: [Usage Examples](#usage-examples), [Lookup Performance](#lookup-performance)

### O(1) / O(n)
- **Description**: Big-O notation for algorithm complexity
- **Context**: Performance comparison of lookup methods
- **Links**: [Lookup Performance](#lookup-performance)

### Set
- **Description**: JavaScript collection of unique values
- **Context**: Can be used for optimized constant lookup
- **Links**: [Set-Based Lookup](#set-based-lookup-optimized)

## Cross-References

### Related Documentation
- [index.ts_docs.md](./index.ts_docs.md) - Main entry point that re-exports this module
- [package.json_docs.md](../package.json_docs.md) - Package configuration
- [tsconfig.json_docs.md](../tsconfig.json_docs.md) - TypeScript settings

## Keyword Statistics

- **Total Keywords**: 20
- **Boolean-related**: 4
- **TypeScript/JavaScript**: 7
- **SQL/Database**: 3
- **Performance**: 3
- **General Programming**: 3
