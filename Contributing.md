**Treat `ng-rewrite` as `main` for now**
#  TL;DR
1. Name your branch appropriately
    1.  `fix_issue-number_short-description-of-issue` for bug fixes. Omit `issue-number` if there is no issue/ticket on GitHub for the bug
    2. `feat_issue-number_feature-name` for features. There should be an issue number for features.
2. Run `npm run pre-commit` before committing your code.
3. Push your changes up and open a PR to `main`
4. Once your changes have been approved they will be squashed into `main`

# If you're new to development start here
**Otherwise skip to [Contribution Process](#contribution-process)**

First off, welcome! This project was designed to help people learn about web development and working with a team. Please don't hesitate to contact me (the current maintainer of this repo) about this project. I'm here to help people learn and if I don't know the answer to your question then I'll help you find an answer.

# Contribution Process
This process is a bit more formal than how your personal or school projects might be. This is meant to emulate a structure that you might encounter if you become a software developer. It might feel overly-complex and tedious, but to ensure this project endures we need to write things down. Part of the job is writing stuff down so the next person can understand what to do. Take the perspective of someone that has no clue what you've written or why you've done things. If someone can understand what and why you've done something before reading your code then that saves that person a lot of time and makes it easier to read your code.

## Getting a Ticket
Take a look at the [issues board](https://github.com/CSSS/csss-site-frontend/issues) and see if there's something unassigned that you'd like to work on. If you have questions or need support on what needs to be done, just ask. We will be monitoring the issues board so that you can start contributing as quickly as possible. If you're interested on working on an issue, leave a comment so that someone knows it has been taken. If you're not in the W3 committee yet, you won't be able to assign yourself to the issue. Once you have submitted your first feature, you'll be added to the W3 committee, so you can easily maintain it.

## Starting Your Changes
### Naming your branch
Whether you've forked the repo or are working directly on here, it helps to keep things tidy. Branches should use underscores for sections and hyphens for different words in the section. I'm partial to the following naming prefixes:

* `fix_issue-number_short-description-of-issue`: Fixes for bugs on the issues board. Omit issue number if there is no issue.

     e.g. `fix_123_readme-wordwrap`, just from the branch I know which issue number it is and what the issue roughly was

* `feat_issue-number_feature-name`

     e.g. `feat_22_exam-bank`, similar to above, we know it's a project or feature, which issue it's linked to and what the project roughly is

* `rf_issue-number_refactor-name`

     e.g. `rf_456_updated-theme`, similar to above, we know it's a refactor, which issue it's linked to and what area the refactor touched

Commands to create a branch locally:
```shell
# Update your local repository with the latest on remote
git fetch

# Make sure you're on `main` first
git switch origin main

# Create your branch
git checkout -b <name-of-local-branch>
```

## Before You Commit
### Ensure code style is consistent with the rest of the repo
To ensure our code has consistent formatting and style, I've set up a few npm commands you should run before pushing up your changes.
These libraries are:
[Prettier](https://prettier.io/) and [ESLint](https://eslint.org/)

Eventually there will be some checks that will block you from getting your changes reviewed until your code is properly formatted. I may add more checks in the future. You can see the ESLint rules I've set up in `eslint.config.mjs`.
You can find the npm commands in `package.json` under `scripts`. The commands are:
```shell
npm run lint   # Runs ESLint to check for code that breaks certain rules
npm run format # Runs Prettier to format your code
```

You can run them both using:
```shell
npm run pre-commit # Runs ESLint and then Prettier
```

If ESLint gives you errors, try and address them. Don't use `eslint-disable` unless there's no other way around something. If you're not sure about something just ask!

Now you're ready to commit your code!

## Submitting your changes for review
### Test your changes locally with `main`
Before pushing your code up, make sure you've [rebased](https://git-scm.com/book/en/v2/Git-Branching-Rebasing) your branch off `main` and test everything again. It's your responsibility to resolve any merge conflicts that may arise. If you're working on the main site that means the app compiles, there are no error pre-commit errors and your feature works exactly how it should. If you're doing work on the static sites, there is no compilation errors, so just make sure your site still works.
```shell
git fetch # Update your local repository with any changes on remote
git rebase origin main # Update your local
```
You can push your code up at this point.

```shell
git push origin <name-of-remote-branch>
```

### Opening a pull request
1. Go to the csss-site-frontend. If you've forked the repo you can do this a [number of ways](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork)
2. Open a pull request (PR) on GitHub with the base as `main` and compare as your branch.
<details>
    <summary>Open a PR on GitHub</summary>
<img width="959" height="302" alt="image" src="https://github.com/user-attachments/assets/a8ba2ff0-f80b-4580-b379-b2c9cc59ba2c" />
</details>

### Request a review
When opening the PR, make sure request a review from someone in the W3 committee. If you don't know who to request, the person who maintains that feature is a good choice. If you don't know that then request a review from the Webmaster.

Someone will review your code and either ask you to make changes or approve it. Once approved, your code will be **squashed**, so write a well-written description of your changes. When the changes are squashed, your smaller commits will be combined together into one big commit, so make sure to provide anything that could be important in the PR message, as that is what the log on git will show. If your code is tied to an issue, add a [closing keyword](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword) to automatically close the issue once your PR is merged in. If your changes close multiple issues make sure to mention all of them.
<details>
    <summary>Closing keywords</summary>
<img width="105" height="276" alt="image" src="https://github.com/user-attachments/assets/5c19f9ea-53d6-458e-bcc8-dabeb691c77c" />

<img width="720" height="318" alt="image" src="https://github.com/user-attachments/assets/2a69fc48-e99d-4fbc-8815-95d7cf474aa7" />
</details>

For a feature:
```markdown
Feature: Exam Bank
closes #123

Description:
Talk about what was added and who it's for.
e.g. Added an exam bank which ..., which is intended to be used for students in CMPT courses.

Features:
* list
* of
* features
* e.g. Added a new tab in the activity: Exam bank
* e.g. Users can view old exams, by year, class and semester
```
For a bug fix:
```markdown
Fix: Word wrap on header in README page
closes #456

Issue(s):
Describe what the bug was.
e.g. On the README page, the typed in message "Computing Science Student Society" was wrapping on letters rather than words.

Root cause:
Explain the root cause of the issue.
e.g. Since the animation used GSAP's split by chars feature, each individual letter was its own inline-block, which means word wrapping wouldn't work since they were all separate divs.

Fix:
Describe your solution.
e.g. Added reverted the letters back to a single div using `split.revert()` once the animation has completed.

(optional) Future issues:
If you foresee your fix causing an issue in the future mention it here. 
If it's something we'll need to address then we can open another issue to address this one.
```
