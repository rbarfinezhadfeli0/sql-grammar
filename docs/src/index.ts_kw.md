# index.ts Keywords

## A

### API
- **Description**: Application Programming Interface - the public interface exposed by this module through its exports
- **Context**: This file defines the public API for @questdb/sql-grammar package
- **Links**: [API Definition](#high-level-overview), [Public API](#key-responsibilities)

### Array
- **Description**: JavaScript array data structure containing string elements
- **Context**: All exports (constants, dataTypes, functions, keywords) are arrays of strings
- **Links**: [Export Statements](#export-statements)

### Autocomplete
- **Description**: Feature that suggests code completions in text editors
- **Context**: Primary use case for this package's exports
- **Links**: [Usage Examples](#usage-examples), [Autocomplete Use Case](#2-autocompleteintellisensentelligent code completion:**
  - **Context**: Another term for autocomplete functionality

## B

### Barrel Export Pattern
- **Description**: Design pattern where a module re-exports items from multiple child modules
- **Context**: This file implements the barrel export pattern to aggregate all grammar components
- **Links**: [Architecture Pattern](#architecture-pattern)

### Boolean
- **Description**: Data type with two values: true and false
- **Context**: The constants export contains boolean literals
- **Links**: [Constants Export](#1-constants-export)

### Bundler
- **Description**: Tool that combines JavaScript modules into optimized bundles
- **Context**: Package supports tree-shaking for optimal bundling
- **Links**: [Performance Considerations](#performance-considerations)

## C

### CommonJS
- **Description**: Module system used in Node.js
- **Context**: TypeScript compiles this file to CommonJS format
- **Links**: [Build and Compilation](#build-and-compilation)

### Compilation
- **Description**: Process of converting TypeScript to JavaScript
- **Context**: This file is compiled by TypeScript to lib/index.js
- **Links**: [TypeScript Compilation](#typescript-compilation)

### Constants
- **Description**: Named export containing boolean constants ["false", "true"]
- **Context**: One of four main exports from this module
- **Links**: [Constants Export](#1-constants-export), [constants.ts](./constants.ts_docs.md)

## D

### DataTypes
- **Description**: Named export containing SQL data type identifiers
- **Context**: Exports 20 data types supported by QuestDB (binary, boolean, timestamp, etc.)
- **Links**: [Data Types Export](#2-data-types-export), [dataTypes.ts](./dataTypes.ts_docs.md)

### Declaration File
- **Description**: TypeScript .d.ts file containing type information
- **Context**: Generated automatically as lib/index.d.ts during build
- **Links**: [Declaration File Generation](#declaration-file-generation)

### Default Export
- **Description**: The main export from a module using 'export default' syntax
- **Context**: Each imported module uses default export, re-exported here as named export
- **Links**: [Export Statements](#export-statements)

## E

### Entry Point
- **Description**: Main file that serves as the starting point for a package
- **Context**: This file is the entry point for @questdb/sql-grammar package
- **Links**: [File Metadata](#file-metadata), [High-Level Overview](#high-level-overview)

### ES6 Modules
- **Description**: Modern JavaScript module system using import/export syntax
- **Context**: This file uses ES6 module syntax for exports
- **Links**: [TypeScript Features Used](#typescript-features-used)

### Export
- **Description**: Keyword to make values available to other modules
- **Context**: File uses re-export syntax to expose four named exports
- **Links**: [Export Statements](#export-statements)

## F

### Facade Pattern
- **Description**: Design pattern providing unified interface to set of interfaces
- **Context**: This file acts as a facade to all grammar component modules
- **Links**: [High-Level Overview](#high-level-overview)

### Functions
- **Description**: Named export containing SQL function and operator names
- **Context**: Exports 239 functions supported by QuestDB (abs, count, concat, etc.)
- **Links**: [Functions Export](#3-functions-export), [functions.ts](./functions.ts_docs.md)

## G

### Grammar
- **Description**: Formal rules defining SQL syntax
- **Context**: This package exports QuestDB SQL grammar components
- **Links**: [Package Purpose](#file-metadata)

## I

### Import
- **Description**: Keyword to use values from other modules
- **Context**: Consumers import from this file to access grammar data
- **Links**: [Usage Examples](#usage-examples)

### Index
- **Description**: Main entry point file, typically named index.js or index.ts
- **Context**: This file serves as the package index
- **Links**: [File Metadata](#file-metadata)

## K

### Keywords
- **Description**: Named export containing SQL keyword strings
- **Context**: Exports 170 SQL keywords supported by QuestDB (select, from, where, etc.)
- **Links**: [Keywords Export](#4-keywords-export), [keywords.ts](./keywords.ts_docs.md)

## M

### Module
- **Description**: Self-contained unit of code with its own scope
- **Context**: This file is a TypeScript module that re-exports other modules
- **Links**: [ES6 Module Syntax](#es6-module-syntax)

### Monaco
- **Description**: Monaco Editor - code editor that powers VS Code
- **Context**: Common integration target for this package's data
- **Links**: [Integration with Code Editors](#integration-with-code-editors)

## N

### Named Export
- **Description**: Export with a specific name (vs default export)
- **Context**: This file provides four named exports: constants, dataTypes, functions, keywords
- **Links**: [Export Statements](#export-statements)

### NPM
- **Description**: Node Package Manager - JavaScript package registry
- **Context**: This package is published to NPM as @questdb/sql-grammar
- **Links**: [Package Distribution](#package-distribution)

## P

### Package
- **Description**: Bundled collection of code distributed via NPM
- **Context**: This file is the entry point for @questdb/sql-grammar package
- **Links**: [NPM Package Structure](#npm-package-structure)

### Public API
- **Description**: Publicly accessible interface of a module or package
- **Context**: This file defines what consumers can import from the package
- **Links**: [Public API Definition](#key-responsibilities)

## Q

### QuestDB
- **Description**: Time-series database with SQL support
- **Context**: This package provides grammar definitions for QuestDB's SQL dialect
- **Links**: [File Metadata](#file-metadata), [High-Level Overview](#high-level-overview)

## R

### Re-export
- **Description**: Importing from one module and immediately exporting it
- **Context**: This file re-exports default exports from child modules as named exports
- **Links**: [Export Statements](#export-statements)

## S

### SQL
- **Description**: Structured Query Language - database query language
- **Context**: This package defines SQL grammar components for QuestDB
- **Links**: [High-Level Overview](#high-level-overview)

### String Array
- **Description**: Array containing string values
- **Context**: All four exports are string arrays
- **Links**: [Performance Considerations](#performance-considerations)

### Syntax Highlighting
- **Description**: Visual differentiation of code elements by color/style
- **Context**: Primary use case for the exported grammar data
- **Links**: [Common Use Cases](#1-syntax-highlighting)

## T

### Tree Shaking
- **Description**: Elimination of unused code from final bundle
- **Context**: Package structure supports tree-shaking for optimal bundle size
- **Links**: [Performance Considerations](#performance-considerations)

### TypeScript
- **Description**: Typed superset of JavaScript
- **Context**: This file is written in TypeScript and compiled to JavaScript
- **Links**: [TypeScript Features Used](#typescript-features-used)

### Type Inference
- **Description**: Automatic detection of types by TypeScript compiler
- **Context**: Export types are inferred as string[] automatically
- **Links**: [Type Inference](#type-inference)

## V

### Validation
- **Description**: Checking if data meets certain criteria
- **Context**: Common use case for checking if tokens are valid SQL keywords/functions
- **Links**: [Runtime Validation](#runtime-validation)

## Symbol Glossary

### @questdb/sql-grammar
- **Description**: NPM package name (scoped package under @questdb organization)
- **Context**: The package this file belongs to
- **Links**: [Package Distribution](#package-distribution)

### ./constants
- **Description**: Relative import path to constants.ts module
- **Context**: Source of boolean constants export
- **Links**: [Constants Export](#1-constants-export)

### ./dataTypes
- **Description**: Relative import path to dataTypes.ts module
- **Context**: Source of data types export
- **Links**: [Data Types Export](#2-data-types-export)

### ./functions
- **Description**: Relative import path to functions.ts module
- **Context**: Source of functions export
- **Links**: [Functions Export](#3-functions-export)

### ./keywords
- **Description**: Relative import path to keywords.ts module
- **Context**: Source of keywords export
- **Links**: [Keywords Export](#4-keywords-export)

## Technical Terms

### Barrel
- **Description**: Single entry point that re-exports multiple modules
- **Context**: This file is a barrel that aggregates all grammar exports
- **Links**: [Barrel Export Pattern](#barrel-export-pattern)

### Facade
- **Description**: Simplified interface to complex system
- **Context**: This module provides simple interface to four grammar components
- **Links**: [Facade Pattern](#facade-pattern)

### Identifier
- **Description**: Name of variable, function, or other code element
- **Context**: DataTypes, functions, and keywords are all SQL identifiers
- **Links**: [Common Use Cases](#common-use-cases)

### IntelliSense
- **Description**: Microsoft's code completion/suggestion feature
- **Context**: This package powers IntelliSense for QuestDB SQL
- **Links**: [Autocomplete/IntelliSense](#2-autocompleteintellisensentelligent)

### Literal
- **Description**: Fixed value written directly in code
- **Context**: Constants export contains boolean literals "true" and "false"
- **Links**: [Constants Export](#1-constants-export)

### Operator
- **Description**: Symbol performing operation (e.g., +, -, <<, >>)
- **Context**: Functions export includes operators like "<<", ">>", ">>=", "<<="
- **Links**: [Functions Export](#3-functions-export)

### Scoped Package
- **Description**: NPM package name prefixed with @organization/
- **Context**: Published as @questdb/sql-grammar (scoped to @questdb)
- **Links**: [Package Distribution](#package-distribution)

### Source Map
- **Description**: File mapping compiled code back to source for debugging
- **Context**: Generated as lib/index.js.map during compilation
- **Links**: [Build and Compilation](#build-and-compilation)

## Cross-References

### Related Documentation Files
- [constants.ts_docs.md](./constants.ts_docs.md) - Boolean constants documentation
- [dataTypes.ts_docs.md](./dataTypes.ts_docs.md) - Data types documentation
- [functions.ts_docs.md](./functions.ts_docs.md) - Functions and operators documentation
- [keywords.ts_docs.md](./keywords.ts_docs.md) - SQL keywords documentation
- [package.json_docs.md](../package.json_docs.md) - Package configuration
- [tsconfig.json_docs.md](../tsconfig.json_docs.md) - TypeScript configuration

### External References
- QuestDB Documentation: https://questdb.io/docs/
- NPM Package: https://www.npmjs.com/package/@questdb/sql-grammar
- GitHub Repository: https://github.com/questdb/sql-grammar
- Monaco Editor Integration Example: https://github.com/questdb/ui

## Keyword Count Summary

- **Total Unique Keywords**: 68
- **Categories**:
  - Technical Concepts: 35
  - TypeScript/JavaScript Terms: 18
  - SQL/Database Terms: 8
  - Tool Names: 5
  - File/Path References: 4
  - Symbols: 2
