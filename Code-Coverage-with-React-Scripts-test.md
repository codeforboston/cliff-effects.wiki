Setting code coverage up on a create react app:

link1: [code coverage from create react app docs](https://github.com/facebook/create-react-app/blob/master/packages/react-scripts/template/README.md#coverage-reporting)
<br/>link2: [use yarn test instead of npm test if you did yarn install](https://github.com/facebook/create-react-app/issues/1363) 

Lastly, codecov needed to be installed to get the shield.
Codecov is a global npm package installed when running TravisCI or CircleCI that hosts your previous and current code coverage information to show the projects progression over time.
Running codecov after the files have been written to the coverage folder, sends the coverage folder info to the codecov website. This service is free for open source projects.

### Three ways to implement test coverage (pros and cons):
#### Implementation 1) `npm run test -- --coverage` inside .travis.yml
**Pros:**
1) Test script left intact in the package.json. 

**Cons:**
1) If a developer wants to know the current line coverage for the application, run the command: 
<br/>`npm run test -- --coverage` in their terminal
2) Clutters the .travis.yml file to have command 
<br/>`npm run test -- --coverage` instead of `npm run test`

#### Implementation 2) Add `"coverage"` script to the package.json: 
**Pros:**
1) Test script intact in the package.json. 
2) If a developer wants to know the current line coverage for the application: 
<br/>`npm run coverage`. 

**Cons:**
1) Clutters the .travis.yml file to have command 
<br/>`npm run test -- --coverage` instead of `npm run test`
2) `.travis.yml` could `npm run coverage` but I feel, that is against convention; 
<br/>someone may cleanup and delete the coverage script.

#### Implementation 3)`package.json`:`"test":"react-scripts test -- --coverage",`
**Pros:**
1) `.travis.yml` only needs to perform `npm run test`
2) Line coverage shown every time npm run test is used. 

**Cons:**
1) Line coverage being shown every time can be too much information.