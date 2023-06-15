## Commit convention
This code base tries to follow convention described in [here](https://www.conventionalcommits.org/en/v1.0.0/#summary).

### Revert
Commit type: `revert`. Footer references the commit SHAs that are being reverted:
```
revert: let us never again speak of the noodle incident

Refs: 676104e, a215868
```

### Type
Must be one of the following:
- build: Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm)
- ci: Changes to our CI configuration files and scripts (example scopes: Travis, Circle, BrowserStack, SauceLabs)
- docs: Documentation only changes
- feat: A new feature
- fix: A bug fix
- perf: A code change that improves performance
- refactor: A code change that neither fixes a bug nor adds a feature
- style: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
- test: Adding missing tests or correcting existing tests
- aux: Auxiliary files (.gitignore, .dockerignore).
- revert: explained above


