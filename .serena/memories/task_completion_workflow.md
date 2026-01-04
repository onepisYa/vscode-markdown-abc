# Task Completion Workflow

## When a Task is Completed

### 1. Build Verification
```bash
# Compile the extension
npm run compile

# Build abcjs bundle
npm run build-abc

# Full production build
npm run package
```

### 2. Code Quality Check
```bash
# Run linter
npm run lint
```

### 3. Testing (if applicable)
```bash
# Compile and run tests
npm run compile-tests
npm run test
```

### 4. Package Verification
```bash
# Package the extension
vsce package

# Verify output exists
ls -la vscode-markdown-abc-*.vsix
```

### 5. Git Workflow
```bash
# Check changes
git status

# Stage relevant files
git add package.json package-lock.json src/ build/

# Commit with descriptive message
git commit -m "type(scope): description"

# Push to remote
git push
```

## Important Notes
- Always run `npm run package` before committing build-related changes
- The `vsce package` command automatically runs `vscode:prepublish` script
- Distribution files are in `.vscodeignore` to keep repository clean