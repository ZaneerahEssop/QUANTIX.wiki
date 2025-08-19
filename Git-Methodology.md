# Git Methodology

## Team Branching Strategy

### Branch Structure
- **`main`** - Production-ready code only
- **Personal branches** for each team member:
  - `raeesa`
  - `imaan` 
  - `zaneerah`
  - `ammaarah`
  - `tariro`
  - `karabo`

### Workflow
```
main ← raeesa (PR review required)
    ← imaan (PR review required)
    ← zaneerah (PR review required)
    ← ammaarah (PR review required)
    ← tariro (PR review required)
    ← karabo (PR review required)
```

## Daily Git Workflow

### Starting Your Work Day
```bash
# Switch to your personal branch
git checkout [your-name]

# Get latest changes from main
git pull origin main

# Start working on your tasks
```

### During Development
```bash
# Make changes and commit regularly
git add .
git commit -m "feat: add user login form"

# Push to your branch frequently
git push origin [your-name]
```

### End of Work Session
```bash
# Ensure all work is pushed to your branch
git push origin [your-name]
```

## Merging to Main

### When Ready to Merge
1. **Push final changes** to your personal branch
2. **Create Pull Request** from your branch → `main`
3. **Add team members as reviewers**
4. **Wait for approval** before merging
5. **Merge after approval**

### Pull Request Requirements
- Clear title describing what was added/changed
- Description of changes made
- At least 1 team member review and approval
- No merge conflicts with main

## Commit Message Format

### Structure
```
type: brief description of change

Optional longer explanation if needed
```

### Examples
```bash
git commit -m "feat: implement user registration"
git commit -m "fix: resolve form validation error"
git commit -m "docs: update README setup instructions"
git commit -m "style: format authentication components"
```

### Commit Types
- **feat**: New feature or functionality
- **fix**: Bug fixes
- **docs**: Documentation updates
- **style**: Code formatting/styling
- **refactor**: Code improvements without new features

## Team Collaboration Rules

### Before Starting Work
1. Check GitHub Projects for your assigned tasks
2. Pull latest changes from main to your branch
3. Communicate what you're working on

### Avoiding Conflicts
- **Stay updated**: Pull from main regularly
- **Communicate**: Let team know about major changes
- **Small commits**: Commit frequently with clear messages
- **File coordination**: Avoid multiple people editing same files

### Code Review Process
1. **Reviewer checks**:
   - Does the code work?
   - Is it clean and readable?
   - Does it match the task requirements?
2. **Approve or request changes**
3. **Merge only after approval**

## Conflict Resolution

### If Your Branch is Behind Main
```bash
# Update your branch with main
git checkout [your-name]
git pull origin main
# Resolve any conflicts, then commit
git push origin [your-name]
```

### If Pull Request Has Conflicts
1. Pull latest main into your branch
2. Resolve conflicts in your code editor
3. Commit the resolution
4. Push updated branch

## Repository Protection

### Protected Main Branch
- No direct commits to main
- Pull requests required
- Review approval required
- Prevents accidental overwrites

### What NOT to Commit
- `.env` files (use `.env.example` instead)
- `node_modules/` folder
- Personal IDE settings
- Temporary/test files

## Quick Reference

```bash
# Essential daily commands
git checkout [your-name]           # Switch to your branch
git pull origin main               # Get latest main changes
git add .                          # Stage changes
git commit -m "type: description"  # Commit with message
git push origin [your-name]        # Push to your branch
```

**Team Members**: raeesa, imaan, zaneerah, ammaarah, tariro, karabo  
**Remember**: Always work on your own branch, create PRs to merge to main!