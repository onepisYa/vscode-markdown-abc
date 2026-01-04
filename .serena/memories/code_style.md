# Code Style and Conventions

## TypeScript Configuration
- **Target**: ES2020
- **Module System**: CommonJS
- **Strict Mode**: Enabled
- **Source Maps**: Enabled
- **Root Directory**: `src/`

## ESLint Rules (Darwin/macOS environment)
```json
{
  "@typescript-eslint/naming-convention": "warn",
  "@typescript-eslint/semi": "warn",
  "curly": "warn",
  "eqeqeq": "warn",
  "no-throw-literal": "warn",
  "semi": "off"  // TypeScript handles semicolons
}
```

## Naming Conventions
- **Functions/Variables**: camelCase
- **Types/Interfaces**: PascalCase
- **Constants**: UPPER_SNAKE_CASE (rarely used)
- **Files**: kebab-case or camelCase for TypeScript

## Code Organization
- Use `export function` for extension API (`activate`, `deactivate`)
- Type annotations are mandatory (strict mode)
- Use JSDoc comments for complex types
- Import order: external libs → internal modules

## File Patterns
- `*.ts` - TypeScript source files (bundled by webpack)
- `*.d.ts` - Type definition files (ignored by ESLint)
- `webpack.config.js` - Build configuration (JavaScript)

## Ignore Patterns
ESLint ignores: `out/`, `dist/`, `**/*.d.ts`
vscodeignore ignores: `src/`, `**/*.ts`, `**/*.map` (for packaging)