# @questdb/sql-grammar Documentation

## Welcome

This is the comprehensive documentation for the **@questdb/sql-grammar** repository, automatically generated to provide complete coverage of all files, modules, and concepts.

## Repository Overview

- **Name**: @questdb/sql-grammar
- **Version**: 1.2.4
- **License**: Apache-2.0
- **Repository**: https://github.com/questdb/sql-grammar
- **NPM Package**: https://www.npmjs.com/package/@questdb/sql-grammar
- **Commit**: 5de270ee9f06f3ac63fc8017671064d8d0c6aed6

### Purpose

This package provides a comprehensive collection of SQL grammar components for QuestDB:
- **170 SQL keywords** (select, from, where, etc.)
- **239 SQL functions** (count, timestamp_floor, rnd_uuid4, etc.)
- **20 Data types** (timestamp, symbol, geohash, etc.)
- **2 Constants** (true, false)

**Total: 431 SQL language elements**

## Quick Navigation

### Core Documentation
- [Comprehensive Book](./comprehensive_book.md) - Complete guide stitched from all documentation
- [Global Keywords Index](./keywords.md) - A-Z index of all keywords across the repository
- [Verification Report](./verification_report.md) - Documentation completeness and integrity verification
- [Manifest](./manifest.json) - Metadata, checksums, and generation information

### Directory Documentation

#### [src/](./src/index.md) - Source Files (5 files)
TypeScript source modules containing the grammar definitions:
- [index.ts](./src/index.ts_docs.md) - Main entry point (5 lines)
- [constants.ts](./src/constants.ts_docs.md) - Boolean constants (2 items)
- [dataTypes.ts](./src/dataTypes.ts_docs.md) - SQL data types (20 items)
- [functions.ts](./src/functions.ts_docs.md) - SQL functions (239 items)
- [keywords.ts](./src/keywords.ts_docs.md) - SQL keywords (170 items)

**[→ Explore src/ directory](./src/index.md)**

#### [.github/](./.github/index.md) - GitHub Configuration (2 files)
GitHub-specific configuration and assets:
- [structure.png](./.github/structure.png_docs.md) - Architecture diagram (291 KB)
- [workflows/ci.yml](./.github/workflows/ci.yml_docs.md) - CI/CD pipeline

**[→ Explore .github/ directory](./.github/index.md)**

### Root Files Documentation

#### Core Documentation
- [README.md](./README.md_docs.md) - Project documentation and getting started guide
- [CONTRIBUTING.md](./CONTRIBUTING.md_docs.md) - Contribution guidelines and release process
- [CODEOWNERS](./CODEOWNERS_docs.md) - Code ownership configuration

#### Configuration Files
- [package.json](./package.json_docs.md) - NPM package configuration (v1.2.4)
- [tsconfig.json](./tsconfig.json_docs.md) - TypeScript compiler settings
- [.eslintrc.js](./.eslintrc.js_docs.md) - ESLint linting rules
- [prettier.config.js](./prettier.config.js_docs.md) - Prettier formatting configuration
- [.gitignore](./.gitignore_docs.md) - Git ignore patterns

## Repository Statistics

### Files and Lines
- **Total Files**: 16 (excluding node_modules and generated files)
- **Source Files**: 5 TypeScript modules
- **Configuration Files**: 6 (TypeScript, ESLint, Prettier, Git, NPM)
- **Documentation Files**: 3 (README, CONTRIBUTING, CODEOWNERS)
- **Workflow Files**: 1 GitHub Actions workflow
- **Binary Files**: 1 PNG image
- **Total Lines of Code**: ~500 (excluding comments and blank lines)

### Grammar Statistics
- **SQL Keywords**: 170
- **SQL Functions**: 239
- **Data Types**: 20
- **Constants**: 2
- **Total Grammar Elements**: 431

### Documentation Statistics
- **Documentation Files Generated**: 60+
- **_docs.md Files**: 16 (one per source file)
- **_kw.md Files**: 16 (one per source file)
- **index.md Files**: 4 (per directory)
- **doc.md Files**: 4 (per directory)
- **sub.md Files**: 4 (per directory)
- **Global Files**: 4 (index, keywords, comprehensive_book, verification_report)

## Key Features

### For Users
- ✅ **Zero Dependencies**: No runtime dependencies, only static data
- ✅ **Type Safe**: Full TypeScript support with generated .d.ts files
- ✅ **Small Bundle**: ~6 KB source, ~1.5 KB gzipped
- ✅ **Tree Shakeable**: Import only what you need
- ✅ **Well Documented**: Comprehensive documentation for every component

### For Contributors
- ✅ **Simple Structure**: Just arrays of strings, easy to maintain
- ✅ **Automated Publishing**: GitHub Actions handles NPM releases
- ✅ **Quality Gates**: Linting and type checking on every commit
- ✅ **Clear Guidelines**: CONTRIBUTING.md explains the process

## Common Use Cases

### 1. Syntax Highlighting
```javascript
import { keywords, functions } from "@questdb/sql-grammar"

function highlightSQL(code) {
  // Use keywords and functions arrays to highlight SQL code
}
```

### 2. Autocomplete/IntelliSense
```javascript
import { keywords, functions, dataTypes } from "@questdb/sql-grammar"

function getSuggestions(prefix) {
  return [...keywords, ...functions, ...dataTypes]
    .filter(item => item.startsWith(prefix.toLowerCase()))
}
```

### 3. SQL Validation
```javascript
import { keywords } from "@questdb/sql-grammar"

function isValidKeyword(word) {
  return keywords.includes(word.toLowerCase())
}
```

### 4. Schema Generation
```javascript
import { dataTypes } from "@questdb/sql-grammar"

function validateColumnType(type) {
  if (!dataTypes.includes(type.toLowerCase())) {
    throw new Error(`Invalid data type: ${type}`)
  }
}
```

## Integration Examples

### Monaco Editor (VS Code)
Used by QuestDB Web Console:
```javascript
import { keywords, functions } from "@questdb/sql-grammar"

monaco.languages.registerCompletionItemProvider('questdb-sql', {
  provideCompletionItems: () => ({
    suggestions: [
      ...keywords.map(kw => ({
        label: kw,
        kind: monaco.languages.CompletionItemKind.Keyword
      })),
      ...functions.map(fn => ({
        label: fn,
        kind: monaco.languages.CompletionItemKind.Function
      }))
    ]
  })
})
```

### Grafana DataSource
Used in grafana-datasource project for query building and validation.

## Architecture

### Module Structure
```
@questdb/sql-grammar
├── src/
│   ├── index.ts          → Public API (barrel export)
│   ├── constants.ts      → ["false", "true"]
│   ├── dataTypes.ts      → [20 SQL types]
│   ├── functions.ts      → [239 SQL functions]
│   └── keywords.ts       → [170 SQL keywords]
├── lib/                  → Compiled output (distributed)
│   ├── index.js + .d.ts
│   ├── constants.js + .d.ts
│   ├── dataTypes.js + .d.ts
│   ├── functions.js + .d.ts
│   └── keywords.js + .d.ts
└── package.json          → Package metadata
```

### Data Flow
```
TypeScript Source (src/)
    ↓ (tsc compile)
JavaScript + Declarations (lib/)
    ↓ (npm publish)
NPM Registry (@questdb/sql-grammar)
    ↓ (npm install)
Consumer Applications
    ↓ (import)
SQL Editors, Validators, Generators
```

## Development

### Building
```bash
npm run build    # or: yarn build
# Compiles TypeScript to lib/ directory
```

### Linting
```bash
npm run lint     # or: yarn lint
# Runs ESLint with zero-warning policy
```

### Formatting
```bash
npm run format   # or: yarn format
# Formats code with Prettier
```

### Publishing
Automatic via GitHub Actions:
1. Update version in package.json
2. Submit PR
3. Merge to master
4. GitHub Actions automatically publishes if version > NPM latest

## External Resources

### QuestDB Resources
- **Documentation**: https://questdb.io/docs/
- **Web Console**: https://github.com/questdb/ui
- **Core Repository**: https://github.com/questdb/questdb
- **Slack Community**: https://slack.questdb.io
- **Roadmap**: https://github.com/orgs/questdb/projects/2

### Package Resources
- **NPM Package**: https://www.npmjs.com/package/@questdb/sql-grammar
- **GitHub Repository**: https://github.com/questdb/sql-grammar
- **Issues**: https://github.com/questdb/sql-grammar/issues

## Documentation Guide

### Finding Information

**By File**: Navigate through directory indexes above
**By Keyword**: See [Global Keywords Index](./keywords.md)
**By Topic**: Read the [Comprehensive Book](./comprehensive_book.md)
**By Concept**: Check individual _kw.md files for term definitions

### Documentation Structure

Each file has two documentation files:
- **`filename_docs.md`**: Complete file documentation with examples
- **`filename_kw.md`**: Keywords and terms defined in that file

Each directory has three documentation files:
- **`index.md`**: File listing and quick navigation
- **`doc.md`**: Conceptual documentation and overview
- **`sub.md`**: Consolidated keywords from all files in directory

## Contributing

Contributions are welcome! See [CONTRIBUTING.md](./CONTRIBUTING.md_docs.md) for guidelines.

**Note**: Most SQL grammar additions should come from the core QuestDB project. This repository is downstream and syncs with core changes.

## License

This project is licensed under Apache-2.0. See the repository for full license text.

## Generated Documentation

This documentation was automatically generated on 2025-11-15 using the "World's Best Repo Book Generator and Index Builder."

- **Source Commit**: 5de270ee9f06f3ac63fc8017671064d8d0c6aed6
- **Generation Date**: 2025-11-15
- **Generator Version**: 1.0.0
- **Files Documented**: 16
- **Documentation Files Created**: 60+
- **Total Words**: ~100,000+

---

**[Start Reading →](./comprehensive_book.md)** | **[Browse Keywords →](./keywords.md)** | **[View Verification →](./verification_report.md)**
