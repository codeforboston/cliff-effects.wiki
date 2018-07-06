Setting code coverage up on a create react app:

### Actual Coding Changes/Decisions
[Different options for implementing code coverage for Create React App or Jest](https://github.com/codeforboston/cliff-effects/wiki/Options-for-implementing-test-coverage,-CreateReactApp.)

### Overview 
1) Basically jest and create-react-app require `--coverage` flag to provide code coverage.
2) `codecov` is a package that hosts all coverage reports on a website for transparency.


### Trouble Shooting 
1) Source Document, code coverage from create react app docs, [link1](https://github.com/facebook/create-react-app/blob/master/packages/react-scripts/template/README.md#coverage-reporting)
2) Issue with npm test: use yarn test instead of npm test if you did yarn install, [link2](https://github.com/facebook/create-react-app/issues/1363)
3) **Note:** `--coverage` causes an npm fail if a test is failing in the test suite.