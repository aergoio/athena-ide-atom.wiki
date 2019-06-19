# Release process

## Terms

* apm : atom package manager. Installed with atom.

## Process

1. Update version in package.json (also package-lock.json) && update changelog to that version
2. Update screenshots if necessary
3. Commit 1, 2 with name "Prepare for vx.x.x"
4. Make vx.x.x tag && push it to origin
5. apm publish --tag vx.x.x