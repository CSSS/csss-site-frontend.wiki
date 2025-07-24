# If you're new to development start here
## Otherwise skip to [Starting Your Changes](#starting-your-changes)
First off, welcome! This project was designed to help people learn about web development and working with a team. Please don't hesitate to contact me (the current maintainer of this repo) about this project. I'm here to help people learn and if I don't know the answer to your question then I'll help you find an answer.

# Starting Your Changes
Whether you've forked the repo or are working directly on here, it helps to keep things tidy. Branches should use underscores for sections and hyphens for different words in the section. I'm partial to the following naming prefixes:

* `fix_issue-number_short-description-of-issue`: Fixes for bugs on the issues board.

     e.g. `fix_123_readme-wordwrap`, just from the branch I know which issue number it is and what the issue roughly was

* `feat_issue-number_feature-name`

     e.g. `feat_22_class-dependency-builder`, similar to above, we know it's a project or feature, which issue it's linked to and what the project roughly is

Please try and stick to these naming conventions. Also, try and base everything off of `master`. If you're working on stuff for the Angular rewrite, base your branch off `ng-rewrite`.

# Before You Commit
To ensure our code has consistent formatting and style, I've set up a few npm commands you should run before pushing up your changes.
These libraries are:
[Prettier](https://prettier.io/) and [ESLint](https://eslint.org/)

Eventually there will be some checks that will block you from getting your changes reviewed until your code is properly formatted.
You can find the npm commands in `package.json` under `scripts`. The commands are:
```
npm run lint   // Runs ESLint to check for code that breaks certain rules
npm run format // Runs Prettier to format your code
```

You can run them both using:
```
npm run pre-commit // Runs ESLint and then Prettier
```

Now you're ready to commit your code!

# Submitting Your Changes
Before pushing your code up, make sure you've rebased your branch off master and ensured everything still works. If all goes well,
push your code up, open a pull request and now your job is done (for now). Someone will review your code and either ask you to make changes or approve it. Once approved, if you're submitting your code to master, please **squash** your changes and give a well-written description describing what your changes are. When the changes are squashed, your tiny commits will be lost and we'll have a clean, singular history on master.