# System Utilities (Darwin/macOS)

## File System Operations
```bash
# List directory contents
ls -la              # Detailed list
ls -la .            # Current directory

# Find files
find . -name "*.ts"  # Find TypeScript files
find . -name "*.json"  # Find JSON files

# Search in files
grep -r "pattern" .  # Recursive search
grep -r "import" src/  # Search in specific dir
```

## Git Commands
```bash
git status          # Check working directory status
git diff            # Show unstaged changes
git diff --cached   # Show staged changes
git add -p          # Interactive staging
git commit -m "msg" # Commit with message
git push            # Push to remote
git log --oneline   # Compact history
```

## Node.js / NPM
```bash
npm install         # Install dependencies
npm install -g pkg  # Install globally
npm run script      # Run npm script
npm ls <pkg>        # Check package dependency tree
```

## VSCode Extension CLI
```bash
code --install-extension file.vsix    # Install extension
code --list-extensions               # List installed
code --uninstall-extension publisher.ext
```

## File Editing
```bash
# View file contents
cat file.txt       # Print entire file
head -n 10 file    # First 10 lines
tail -n 10 file    # Last 10 lines
```

## Process Management
```bash
ps aux | grep node  # Find Node processes
kill <pid>          # Terminate process
```