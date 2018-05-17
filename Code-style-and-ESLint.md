## What's It All About?
**tl;dr;** We're using eslint for consistent code appearance - `npm run lint`. If that means nothing to you, talk to one of us or just go ahead and make your PR with what you've got. If you understand what that means, please run that command before making a PR.

People can write code differently sometimes - extra spaces here, one-liners there. Inconsistent formatting can be hard to read. There's a package called 'eslint' that you can add to your project that let's you set up rules for how things should look. There's some stuff it can automatically fix. **If you're up for it, please do `npm run lint` in your command line before you push to your forked branch to make a PR in order to fix any formatting inconsistencies.** For stuff it can't fix, it'll print a bunch of warnings so people can fix them by hand. Right now, we've got a heck of a lot of them, but in future it'll be useful for you to look at the ones you get and fix what you can.

Secondly, if you set up your code editor right, this package will mark code in your editor that isn't following those rules and give you hints on how you may be able to fix the code. That will mean that you can take care of the warnings that apply to you much more easily.

If this is all too much, just make your PR and we'll deal with the formatting later.

## See All Warnings in the Command Line
- Run `npm run lint`. Warnings and errors for each file with issues should appear. Feel free to fix some issues, prioritizing errors. If you do this, make a PR just for those linting fixes.

## Editor Linting Setup Instructions

### Goal
If you do the setup right, code formatting issue and warning highlights should appear in whatever file you have open.

### Atom
- With your editor's package manager, install the Atom package `linter-eslint` (including dependencies).

### VSCode
- Click the install link on the [vscode-eslint package page](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint), which will open the extension in VSCode and allow you to install it there.

### Sublime Text
You'll have to have Sublime Text's package manager installed (it may be installed already).
1. Press shift+cmd+p to open the package manager.
2. Type in 'install package' and select 'Package Control: Install Package'.
3. Type in 'SublimeLinter 3' (SublimeLinter3? SublimeLinter?) and select it.
4. Do steps 1 and 2 again and type in 'SublimeLinter-eslint' and select that.
5. You should be ready to go.