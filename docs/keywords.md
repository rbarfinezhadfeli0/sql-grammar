# Global Keywords Index A→Z

This document provides an alphabetical index of all keywords, concepts, and terms found across the entire @questdb/sql-grammar repository documentation.

---

## A

### Aggregate Function
- **Description**: SQL function that combines multiple rows into a single result value
- **Examples**: count, sum, avg, min, max, stddev, variance
- **Source Files**: functions.ts
- **Related**: Window Function, Group By, Having
- **[→ Full Documentation](./src/functions.ts_docs.md#aggregate-functions-12-functions)

### API (Application Programming Interface)
- **Description**: Public interface exposed by a module for external consumption
- **Context**: index.ts defines the public API for @questdb/sql-grammar
- **Pattern**: Barrel Export Pattern, Facade Pattern
- **[→ Full Documentation](./src/index.ts_docs.md#high-level-overview)

### Apache-2.0
- **Description**: Open source software license permitting commercial use
- **Context**: License for this project
- **Source Files**: package.json
- **[→ Full Documentation](./package.json_docs.md)

### Architecture Diagram
- **Description**: Visual representation of system structure and data flow
- **Context**: structure.png shows package architecture
- **Format**: PNG image (291 KB)
- **[→ Full Documentation](./.github/structure.png_docs.md)

### Array
- **Description**: JavaScript/TypeScript data structure containing ordered elements
- **Context**: All grammar exports (constants, dataTypes, functions, keywords) are string arrays
- **Performance**: O(n) lookup with includes(), O(1) with Set conversion
- **[→ Full Documentation](./src/index.ts_docs.md#export-statements)

### Autocomplete
- **Description**: Feature suggesting code completions as user types
- **Context**: Primary use case for this package's data
- **Implementations**: Monaco Editor, VS Code, Web Console
- **[→ Full Documentation](./src/index.ts_docs.md#2-autocompleteintellisensentelligent)

## B

### Barrel Export Pattern
- **Description**: Design pattern where module re-exports from multiple children
- **Context**: index.ts re-exports constants, dataTypes, functions, keywords
- **Benefits**: Single import location, tree-shakeable, clean API
- **[→ Full Documentation](./src/index.ts_docs.md#architecture-pattern)

### Binary File
- **Description**: Non-text file stored in binary format
- **Context**: structure.png is a binary PNG image
- **Handling**: Documented metadata only, content not analyzed
- **[→ Full Documentation](./.github/structure.png_docs.md)

### Boolean
- **Description**: Data type with two possible values: true and false
- **Constants**: "false", "true" (in constants.ts)
- **Data Type**: boolean (in dataTypes.ts)
- **[→ Full Documentation](./src/constants.ts_docs.md)

### Build
- **Description**: Process of compiling TypeScript source to JavaScript
- **Command**: `npm run build` or `yarn build`
- **Tool**: TypeScript compiler (tsc)
- **Output**: lib/ directory
- **[→ Full Documentation](./tsconfig.json_docs.md)

## C

### Case-Insensitive
- **Description**: Text comparison ignoring uppercase/lowercase differences
- **Context**: QuestDB SQL is case-insensitive for keywords, functions, types
- **Implementation**: Use .toLowerCase() before comparison
- **[→ Full Documentation](./src/keywords.ts_docs.md#case-sensitivity)

### CI/CD (Continuous Integration/Continuous Deployment)
- **Description**: Automated pipeline for building, testing, and deploying code
- **Implementation**: GitHub Actions workflow (ci.yml)
- **Triggers**: Every push to repository
- **[→ Full Documentation](./.github/workflows/ci.yml_docs.md)

### Code Ownership
- **Description**: GitHub feature assigning review responsibility
- **Configuration**: CODEOWNERS file
- **Owner**: @questdb/engineering team
- **[→ Full Documentation](./CODEOWNERS_docs.md)

### CommonJS
- **Description**: Node.js module system using require/exports
- **Context**: TypeScript compiles to CommonJS format
- **Configuration**: `"module": "commonjs"` in tsconfig.json
- **[→ Full Documentation](./tsconfig.json_docs.md)

### Constants
- **Description**: Fixed values that don't change
- **Module**: constants.ts
- **Values**: ["false", "true"]
- **Count**: 2
- **[→ Full Documentation](./src/constants.ts_docs.md)

### Contributing
- **Description**: Process and guidelines for adding code to project
- **Document**: CONTRIBUTING.md
- **Process**: Update package.json version → PR → Auto-publish
- **[→ Full Documentation](./CONTRIBUTING.md_docs.md)

## D

### Data Types
- **Description**: SQL type system defining how data is stored
- **Module**: dataTypes.ts
- **Count**: 20 types
- **Categories**: Numeric (8), String (3), Temporal (3), Specialized (6)
- **Notable**: symbol, timestamp, geohash, ipv4 (QuestDB-specific)
- **[→ Full Documentation](./src/dataTypes.ts_docs.md)

### DDL (Data Definition Language)
- **Description**: SQL statements for defining database structure
- **Keywords**: create, alter, drop, table, column, index, etc.
- **Count**: ~25 keywords
- **[→ Full Documentation](./src/keywords.ts_docs.md#data-definition-language-ddl)

### DML (Data Manipulation Language)
- **Description**: SQL statements for manipulating data
- **Keywords**: select, insert, update, delete, upsert, truncate
- **Count**: ~15 keywords
- **[→ Full Documentation](./src/keywords.ts_docs.md#data-manipulation-language-dml)

### Declaration File
- **Description**: TypeScript .d.ts file containing type information
- **Generation**: Automatic during tsc build
- **Purpose**: Enables type-safe consumption of package
- **[→ Full Documentation](./tsconfig.json_docs.md)

### Default Export
- **Description**: Main export from module using 'export default' syntax
- **Context**: constants, dataTypes, functions, keywords use default exports
- **Re-export**: index.ts re-exports as named exports
- **[→ Full Documentation](./src/index.ts_docs.md#export-statements)

## E

### ES5 (ECMAScript 5)
- **Description**: JavaScript language standard from 2009
- **Context**: TypeScript compilation target
- **Reason**: Broad browser compatibility
- **[→ Full Documentation](./tsconfig.json_docs.md)

### ES6 Modules
- **Description**: Modern JavaScript module system with import/export
- **Context**: Source files use ES6 syntax
- **Compilation**: Converted to CommonJS for distribution
- **[→ Full Documentation](./src/index.ts_docs.md#es6-module-syntax)

### ESLint
- **Description**: JavaScript and TypeScript code linter
- **Configuration**: .eslintrc.js
- **Rules**: Standard style + TypeScript + Prettier integration
- **Policy**: Zero warnings allowed
- **[→ Full Documentation](./.eslintrc.js_docs.md)

### Export
- **Description**: Making values available to other modules
- **Types**: Named export, default export, re-export
- **Context**: All source files export arrays, index.ts re-exports all
- **[→ Full Documentation](./src/index.ts_docs.md#export-statements)

## F

### Facade Pattern
- **Description**: Structural pattern providing simplified interface to complex system
- **Context**: index.ts is facade to four grammar modules
- **Benefits**: Simplified imports, encapsulation, flexibility
- **[→ Full Documentation](./src/index.ts_docs.md#architecture-pattern)

### False
- **Description**: Boolean constant literal representing logical false
- **Value**: "false" (lowercase string)
- **Source**: constants.ts[0]
- **[→ Full Documentation](./src/constants.ts_docs.md#1-false)

### Functions
- **Description**: SQL operations, functions, and operators
- **Module**: functions.ts
- **Count**: 239 items
- **Categories**: Aggregate, String, Math, Date/Time, Random, Window, PostgreSQL, System
- **[→ Full Documentation](./src/functions.ts_docs.md)

## G

### Geohash
- **Description**: Geospatial hash encoding for location data
- **Type**: Data type in dataTypes.ts
- **Context**: QuestDB-specific for spatial-temporal queries
- **[→ Full Documentation](./src/dataTypes.ts_docs.md#geospatial-type-1-type)

### GitHub Actions
- **Description**: CI/CD automation platform by GitHub
- **Usage**: Automated build, test, and NPM publishing
- **Workflow**: .github/workflows/ci.yml
- **[→ Full Documentation](./.github/workflows/ci.yml_docs.md)

### Git Ignore
- **Description**: Patterns specifying files Git should not track
- **Configuration**: .gitignore
- **Ignored**: lib/, node_modules/, .DS_Store, *.log, package-lock.json
- **[→ Full Documentation](./.gitignore_docs.md)

### Grammar
- **Description**: Formal rules defining language syntax
- **Context**: This package defines QuestDB SQL grammar
- **Components**: Keywords, functions, data types, constants
- **[→ Full Documentation](./src/index.ts_docs.md#high-level-overview)

## H

### .github
- **Description**: Special directory for GitHub platform configuration
- **Contents**: Workflows, issue templates, assets
- **Files**: ci.yml workflow, structure.png diagram
- **[→ Full Documentation](./.github/index.md)

## I

### Immutability
- **Description**: Property that data cannot be modified after creation
- **Context**: Exported arrays should be treated as immutable
- **Best Practice**: Use Object.freeze() or create copies before modifying
- **[→ Full Documentation](./src/constants.ts_docs.md#data-integrity)

### Import
- **Description**: Using values from other modules
- **Syntax**: `import { keywords } from "@questdb/sql-grammar"`
- **Types**: Named import, default import, namespace import
- **[→ Full Documentation](./src/index.ts_docs.md#usage-examples)

### IntelliSense
- **Description**: Microsoft's code completion and suggestion feature
- **Context**: Package powers IntelliSense for QuestDB SQL editors
- **Related**: Autocomplete, Monaco Editor
- **[→ Full Documentation](./src/index.ts_docs.md#common-use-cases)

### IPv4
- **Description**: Internet Protocol version 4 address type
- **Type**: Data type in dataTypes.ts (QuestDB-specific)
- **Storage**: 32-bit integer
- **[→ Full Documentation](./src/dataTypes.ts_docs.md#network-type-1-type)

## J

### JavaScript
- **Description**: Programming language for web and Node.js
- **Context**: TypeScript compiles to JavaScript
- **Output**: lib/ directory contains compiled .js files
- **[→ Full Documentation](./tsconfig.json_docs.md)

### Join
- **Description**: SQL operation combining rows from multiple tables
- **Keywords**: join, inner, outer, left, right, full, cross, natural, asof
- **QuestDB**: asof join for time-series data
- **[→ Full Documentation](./src/keywords.ts_docs.md#join-operations)

## K

### Keywords
- **Description**: SQL reserved words recognized by parser
- **Module**: keywords.ts
- **Count**: 170 items
- **Categories**: DDL, DML, DQL, Joins, QuestDB-specific
- **[→ Full Documentation](./src/keywords.ts_docs.md)

## L

### License
- **Description**: Legal terms for using and distributing software
- **Type**: Apache-2.0
- **Source**: package.json
- **[→ Full Documentation](./package.json_docs.md)

### Linting
- **Description**: Static code analysis for errors and style
- **Tool**: ESLint with TypeScript support
- **Command**: `npm run lint` or `yarn lint`
- **Policy**: Zero warnings allowed
- **[→ Full Documentation](./.eslintrc.js_docs.md)

### Literal
- **Description**: Fixed value written directly in code
- **Examples**: "false", "true", 42, "hello"
- **Context**: Constants are boolean literals
- **[→ Full Documentation](./src/constants.ts_docs.md)

## M

### Manifest
- **Description**: Metadata file about documentation generation
- **File**: manifest.json
- **Contents**: Repo fingerprint, file counts, checksums, timestamps
- **[→ Full Documentation](./manifest.json)

### Monaco Editor
- **Description**: Code editor component powering VS Code
- **Usage**: QuestDB Web Console uses this package with Monaco
- **Integration**: Autocomplete and syntax highlighting
- **[→ Full Documentation](./README.md_docs.md)

### Module
- **Description**: Self-contained unit of code with own scope
- **Pattern**: Each TypeScript file is a module
- **System**: ES6 modules (source), CommonJS (output)
- **[→ Full Documentation](./src/index.ts_docs.md#es6-module-syntax)

## N

### Named Export
- **Description**: Export with specific identifier
- **Context**: index.ts exports constants, dataTypes, functions, keywords
- **Syntax**: `export { default as name }`
- **[→ Full Documentation](./src/index.ts_docs.md#export-statements)

### node_modules
- **Description**: Directory containing NPM dependencies
- **Status**: Ignored by Git (.gitignore)
- **Installation**: Created by `npm install` or `yarn install`
- **[→ Full Documentation](./.gitignore_docs.md)

### NPM (Node Package Manager)
- **Description**: Package registry and manager for JavaScript
- **Package**: @questdb/sql-grammar
- **Publishing**: Automated via GitHub Actions
- **[→ Full Documentation](./package.json_docs.md)

## O

### Operators
- **Description**: Symbols or keywords performing operations
- **SQL Operators**: <<, >>, <<=, >>=, and, or, not, between, in, like, ilike
- **Source**: functions.ts (7 operators)
- **[→ Full Documentation](./src/functions.ts_docs.md#operators-7-operators)

## P

### package.json
- **Description**: NPM package configuration and metadata file
- **Version**: 1.2.4
- **Scripts**: build, lint, format
- **Dependencies**: Zero runtime, 12 dev dependencies
- **[→ Full Documentation](./package.json_docs.md)

### PostgreSQL
- **Description**: Open source relational database
- **Compatibility**: 40+ pg_* functions for tool compatibility
- **Purpose**: Allow PostgreSQL tools to work with QuestDB
- **[→ Full Documentation](./src/functions.ts_docs.md#postgresql-compatibility-40-functions)

### Prettier
- **Description**: Opinionated code formatter
- **Configuration**: prettier.config.js
- **Style**: No semicolons, trailing commas, arrow parens always
- **[→ Full Documentation](./prettier.config.js_docs.md)

### Public API
- **Description**: Externally accessible interface of package
- **Definition**: Defined in index.ts
- **Exports**: constants, dataTypes, functions, keywords
- **[→ Full Documentation](./src/index.ts_docs.md#key-responsibilities)

## Q

### QuestDB
- **Description**: High-performance time-series database with SQL
- **SQL Dialect**: Standard SQL + time-series extensions
- **Extensions**: asof joins, sample by, symbol type, designated timestamp
- **Website**: https://questdb.io
- **[→ Full Documentation](./README.md_docs.md)

## R

### Random Functions
- **Description**: SQL functions generating random/test data
- **Prefix**: rnd_*
- **Count**: 25+ functions
- **Examples**: rnd_int, rnd_double, rnd_uuid4, rnd_timestamp, rnd_symbol
- **Purpose**: Generate test data, long_sequence integration
- **[→ Full Documentation](./src/functions.ts_docs.md#random-data-generation)

### README
- **Description**: Primary project documentation file
- **Format**: Markdown
- **Contents**: Installation, usage, resources, contribution
- **[→ Full Documentation](./README.md_docs.md)

### Re-export
- **Description**: Importing from module and immediately exporting
- **Pattern**: index.ts re-exports all grammar modules
- **Syntax**: `export { default as name } from "./module"`
- **[→ Full Documentation](./src/index.ts_docs.md#export-statements)

### Reserved Word
- **Description**: Keyword that cannot be used as identifier without quoting
- **Count**: 170 keywords in keywords.ts
- **Handling**: Quote identifiers matching keywords: `"select"` as table name
- **[→ Full Documentation](./src/keywords.ts_docs.md)

## S

### Scoped Package
- **Description**: NPM package with @ prefix namespace
- **Name**: @questdb/sql-grammar
- **Scope**: @questdb organization
- **[→ Full Documentation](./package.json_docs.md)

### Semicolons
- **Description**: JavaScript statement terminators
- **Style**: Disabled (semi: false) following Standard style
- **Configuration**: prettier.config.js
- **[→ Full Documentation](./prettier.config.js_docs.md)

### Source Maps
- **Description**: Files mapping compiled code back to source for debugging
- **Extension**: .js.map
- **Generation**: Enabled in tsconfig.json
- **[→ Full Documentation](./tsconfig.json_docs.md)

### SQL (Structured Query Language)
- **Description**: Domain-specific language for database management
- **Dialect**: QuestDB SQL (standard + time-series extensions)
- **Components**: Keywords, functions, data types, operators
- **[→ Full Documentation](./README.md_docs.md)

### String Array
- **Description**: JavaScript array containing string values
- **Context**: All exports are string arrays
- **Type**: `string[]` in TypeScript
- **[→ Full Documentation](./src/constants.ts_docs.md#array-structure)

### Symbol
- **Description**: QuestDB data type for interned strings
- **Purpose**: Memory-efficient storage of repeated values
- **Use Cases**: Sensor names, tags, categories, enums
- **Performance**: Optimized for low-cardinality data
- **[→ Full Documentation](./src/dataTypes.ts_docs.md#qwestdb-specific-types)

### Syntax Highlighting
- **Description**: Visual differentiation of code elements by color/style
- **Context**: Primary use case for this package
- **Implementation**: Monaco, VS Code, Web Console
- **[→ Full Documentation](./src/index.ts_docs.md#common-use-cases)

## T

### Time-Series
- **Description**: Data organized by time, primary QuestDB use case
- **Functions**: timestamp_floor, timestamp_ceil, timestamp_sequence, sample by
- **Types**: timestamp, interval, date
- **Keywords**: asof, sample, align
- **[→ Full Documentation](./src/functions.ts_docs.md#time-series-functions)

### Timestamp
- **Description**: Data type for point in time with microsecond precision
- **Type**: Primary time-series type in QuestDB
- **Storage**: 64-bit integer (microseconds since epoch)
- **[→ Full Documentation](./src/dataTypes.ts_docs.md#temporal-types-3-types)

### Tree Shaking
- **Description**: Dead code elimination by bundlers
- **Context**: Package structure supports tree-shaking
- **Benefit**: Import only needed exports, smaller bundles
- **[→ Full Documentation](./src/index.ts_docs.md#performance-considerations)

### True
- **Description**: Boolean constant literal representing logical true
- **Value**: "true" (lowercase string)
- **Source**: constants.ts[1]
- **[→ Full Documentation](./src/constants.ts_docs.md#2-true)

### tsconfig.json
- **Description**: TypeScript compiler configuration
- **Target**: ES5 for compatibility
- **Module**: CommonJS for Node.js
- **Strict**: true (full type safety)
- **[→ Full Documentation](./tsconfig.json_docs.md)

### TypeScript
- **Description**: Typed superset of JavaScript
- **Version**: 3.9.6
- **Usage**: All source files are .ts
- **Compilation**: To JavaScript via tsc
- **[→ Full Documentation](./tsconfig.json_docs.md)

### Type Inference
- **Description**: Automatic type detection by TypeScript
- **Context**: Array types inferred as string[] or literal union types
- **[→ Full Documentation](./src/index.ts_docs.md#type-inference)

## U

### UUID (Universally Unique Identifier)
- **Description**: 128-bit identifier guaranteed unique
- **Type**: Data type in dataTypes.ts
- **Function**: rnd_uuid4() generates random UUIDs
- **[→ Full Documentation](./src/dataTypes.ts_docs.md#identifier-type-1-type)

## V

### Validation
- **Description**: Checking data against rules/schema
- **Use Cases**: Validating SQL keywords, function names, data types
- **Implementation**: Check if token in exported arrays
- **[→ Full Documentation](./src/index.ts_docs.md#runtime-validation)

### Version
- **Description**: Package version number following semver
- **Current**: 1.2.4
- **Location**: package.json
- **Publishing**: Auto-publish on version bump
- **[→ Full Documentation](./package.json_docs.md)

## W

### WAL (Write-Ahead Log)
- **Description**: QuestDB transaction logging mechanism
- **Keywords**: wal, squash, txn
- **Functions**: wal_tables
- **[→ Full Documentation](./src/keywords.ts_docs.md#qwestdb-specific-extensions)

### Window Functions
- **Description**: Functions operating over row sets (windows)
- **Functions**: lag, lead, first_value, row_number, rank
- **Keywords**: over, partition, rows, range, preceding, following
- **Count**: 5 functions
- **[→ Full Documentation](./src/functions.ts_docs.md#window-functions-5-functions)

### Workflow
- **Description**: Automated process defined in YAML
- **File**: .github/workflows/ci.yml
- **Purpose**: CI/CD automation
- **[→ Full Documentation](./.github/workflows/ci.yml_docs.md)

## Y

### Yarn
- **Description**: Fast JavaScript package manager
- **Usage**: Preferred package manager for this project
- **Lock File**: yarn.lock (version 1)
- **Caching**: Used in CI/CD for faster builds
- **[→ Full Documentation](./.github/workflows/ci.yml_docs.md)

---

## Statistics

- **Total Keywords**: 100+
- **Categories**:
  - TypeScript/JavaScript: ~30%
  - SQL/Database: ~40%
  - QuestDB-Specific: ~15%
  - Tools/Configuration: ~10%
  - General Programming: ~5%

## Related Documentation

- [Comprehensive Book](./comprehensive_book.md) - Complete narrative documentation
- [Index](./index.md) - Main documentation index
- [Verification Report](./verification_report.md) - Documentation completeness
- [Manifest](./manifest.json) - Generation metadata

**[← Back to Index](./index.md)**
