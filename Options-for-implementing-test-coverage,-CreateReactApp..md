#### Currently, The cliff-effects group is in favor of option number 2.
#### Auxiliary wiki page, see Guide Code-Coverage-with-React-Scripts-test for [overview](https://github.com/codeforboston/cliff-effects/wiki/Guide:-Code-Coverage-with-%22react-scripts-test%22)

1) Change package.json test script completely. [#634](https://github.com/codeforboston/cliff-effects/pull/634)
```javascript
// package.json add test script;
"test": "react-scripts test --coverage",
// .travis.yml
npm install -g codecov
npm test && codecov
```
2) Add coverage script and change test script in .travis.yml [#632](https://github.com/codeforboston/cliff-effects/pull/632)
```javascript
// package.json add coverage script;
"coverage": "react-scripts test --coverage",
// .travis.yml
npm install -g codecov
npm test --coverage && codecov
```
3) Only change test script in .travis.yml [#631](https://github.com/codeforboston/cliff-effects/pull/631)
```javascript
// .travis.yml
npm install -g codecov
npm test --coverage && codecov
```