## What's It All About?

**tl;dr;** We're using eslint for consistent code appearance - `npm run lint`. If that means nothing to you, talk to one of us or just go ahead and make your PR with what you've got. If you understand what that means, please run that command before making a PR.

People can write code differently sometimes - extra spaces here, one-liners there. Inconsistent formatting can be hard to read. There's a package called 'eslint' that you can add to your project that let's you set up rules for how things should look. There's some stuff it can automatically fix. **If you're up for it, please do `npm run lint` in your command prompt before you push to your forked branch to make a PR in order to fix any formatting inconsistencies.** For stuff it can't fix, it'll print a bunch of warnings so people can fix them by hand. Right now, we've got a heck of a lot of them, but in future it'll be useful for you to look at the ones you get and fix what you can.

Secondly, if you set up your code editor right, this package will mark code in your editor that isn't following those rules and give you hints on how you may be able to fix the code. That will mean that you can take care of the warnings that apply to you much more easily.

If this is all too much, just make your PR and we'll deal with the formatting later.

## Editor Linting Setup Instructions

To use eslint to _view_ current style issues, do one of the following:
- Command line: with a branch derived from the current 'dev' branch checked out and all packages installed with `npm install`, run `npm run lint`. Warnings and errors for each file with issues should appear. Fix some issues, prioritizing errors.

- If you use Atom: install the package `linter-eslint` (including dependencies). Then issues and warnings should appear inline in each file when you have the project open.

- If you use VSCode: Install the package `vscode-eslint`. Click the install link on [this page](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint), which will open the extension in VSCode and allow you to install it there. Issues and warnings should appear inline in each file when you have the project open.