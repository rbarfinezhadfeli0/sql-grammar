# tsconfig.json Documentation

## File Metadata

- **File Path**: `tsconfig.json`
- **File Type**: JSON - TypeScript Configuration
- **Lines of Code**: 15
- **Size**: 289 bytes
- **Purpose**: TypeScript compiler configuration

## Compiler Options

### Target and Module
- **target**: `"es5"` - Compile to ES5 for broad compatibility
- **module**: `"commonjs"` - Use CommonJS module system (Node.js)

### Type Checking
- **strict**: `true` - Enable all strict type checking options
- **skipLibCheck**: `true` - Skip type checking of declaration files (.d.ts)
- **forceConsistentCasingInFileNames**: `true` - Ensure consistent file name casing

### Module Resolution
- **esModuleInterop**: `true` - Enable interoperability between CommonJS and ES modules

### Output
- **outDir**: `"lib"` - Output compiled JavaScript to lib/ directory
- **declaration**: `true` - Generate .d.ts declaration files
- **sourceMap**: `true` - Generate .js.map source maps for debugging

### Include
- **include**: `["src"]` - Only compile files in src/ directory

## Build Output Structure

```
lib/
├── index.js
├── index.d.ts
├── index.js.map
├── constants.js
├── constants.d.ts
├── constants.js.map
├── dataTypes.js
├── dataTypes.d.ts
├── dataTypes.js.map
├── functions.js
├── functions.d.ts
├── functions.js.map
├── keywords.js
├── keywords.d.ts
└── keywords.js.map
```

## Related Files

- [package.json](./package.json_docs.md) - References this configuration
- [src/](./src/index.ts_docs.md) - Source files to compile

## Summary

- ✅ ES5 target for compatibility
- ✅ Strict type checking enabled
- ✅ Generates declarations and source maps
- ✅ Outputs to lib/ directory
