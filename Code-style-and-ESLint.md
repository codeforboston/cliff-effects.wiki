We just added the linting tool eslint to make our code style more clear and consistent. Using the `--fix` option, it fixed many issues automatically, but several others (many relating to jsdoc comments) are still present. We should gradually fix these (while also avoiding introducing more issues in new features).

To use eslint to _view_ current style issues, do one of the following:
- Command line: with a branch derived from the current 'dev' branch checked out and all packages installed with `npm install`, run `npm run lint`. Warnings and errors for each file with issues should appear. Fix some issues, prioritizing errors.

- If you use Atom: install the package `linter-eslint` (including dependencies). Then issues and warnings should appear inline in each file when you have the project open.

- If you use VSCode: Install the package `vscode-eslint`. Click the install link on [this page](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint), which will open the extension in VSCode and allow you to install it there. Issues and warnings should appear inline in each file when you have the project open.