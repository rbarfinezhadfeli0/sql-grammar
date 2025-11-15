# package.json Documentation

## File Metadata

- **File Path**: `package.json`
- **File Type**: JSON - NPM Package Configuration
- **Lines of Code**: 43
- **Size**: 1.2 KB
- **Purpose**: Defines package metadata, scripts, and dependencies

## Package Information

### Identity
- **Name**: `@questdb/sql-grammar` (scoped package)
- **Version**: `1.2.4`
- **Description**: List of keywords, functions and constants that QuestDB supports
- **Author**: QuestDB
- **License**: Apache-2.0

### Repository
- **Type**: git
- **URL**: git+ssh://git@github.com/questdb/sql-grammar.git
- **Homepage**: https://github.com/questdb/sql-grammar
- **Issues**: https://github.com/questdb/sql-grammar/issues

## Configuration

### Main Entry Point
```json
"main": "lib/index.js"
```
Points to compiled JavaScript in lib/ directory

### Files Included in Package
```json
"files": ["lib/**/*"]
```
Only distributes compiled output, not source

### Scripts
- **build**: `tsc` - Compiles TypeScript to JavaScript
- **format**: `prettier --write "src/*.ts"` - Formats source code
- **lint**: `eslint src/*.ts --max-warnings=0 --config .eslintrc.js` - Lints code with zero warnings allowed

## Dependencies

### Development Dependencies (12 packages)

**TypeScript & ESLint**:
- `typescript`: 3.9.6 - TypeScript compiler
- `@typescript-eslint/eslint-plugin`: 3.6.1
- `@typescript-eslint/parser`: 3.6.1

**ESLint**:
- `eslint`: 7.4.0 - JavaScript linter
- `eslint-config-prettier`: 6.11.0
- `eslint-config-standard`: 14.1.1
- `eslint-plugin-babel`: 5.3.1
- `eslint-plugin-import`: 2.22.0
- `eslint-plugin-node`: 11.1.0
- `eslint-plugin-prettier`: 3.1.4
- `eslint-plugin-promise`: 4.2.1
- `eslint-plugin-standard`: 4.0.1

**Prettier**:
- `prettier`: 2.0.5 - Code formatter

### No Runtime Dependencies
Package has zero runtime dependencies - only static arrays!

## Related Files

- [tsconfig.json](./tsconfig.json_docs.md) - TypeScript configuration
- [.eslintrc.js](./.eslintrc.js_docs.md) - ESLint rules
- [prettier.config.js](./prettier.config.js_docs.md) - Prettier configuration
- [src/index.ts](./src/index.ts_docs.md) - Source entry point

## Summary

- ✅ Version 1.2.4 published to NPM
- ✅ Zero runtime dependencies
- ✅ Apache-2.0 licensed
- ✅ Well-configured build and quality tools
- ✅ Distributes only compiled output (lib/)
