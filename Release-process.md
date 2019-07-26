# Release process

## Terms

* apm : atom package manager. Installed with atom.

## Process

1. `rm -rf node_modules && npm install && npm run build`
2. Regression test && test new features if exist
3. Update version in package.json (also package-lock.json by `npm install`) && update changelog to that version
4. Update screenshots if necessary
5. git add . && git commit -m "Prepare for vx.x.x"
6. Make vx.x.x tag && push it to origin
7. apm publish --tag vx.x.x