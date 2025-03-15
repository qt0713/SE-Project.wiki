### Branch Naming Convention
- `feature/[feature-name]` - For new features
- `bugfix/[bug-description]` - For bug fixes
- `hotfix/[issue-description]` - For critical production fixes
- `release/[version]` - For release preparation

### Commit Message Format
```
[type]: [brief description]

[detailed description]

[issue reference]
```

Types include:
- feat: New feature
- fix: Bug fix
- docs: Documentation changes
- style: Formatting, missing semi colons, etc
- refactor: Code changes that neither fix bugs nor add features
- test: Adding tests
- chore: Maintenance tasks

### Pull Request Process
1. Create feature branch from development
2. Implement changes with appropriate tests
3. Submit PR with detailed description of changes
4. Assign at least one reviewer
5. Address review comments
6. Merge only after approval and passing CI checks

### Code Review Checklist
- Code follows project style guide
- Unit tests cover new functionality
- No unnecessary dependencies introduced
- Documentation updated if applicable
- No obvious logic errors or edge cases missed