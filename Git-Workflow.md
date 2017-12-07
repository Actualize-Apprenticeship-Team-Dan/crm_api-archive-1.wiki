# Actualize Apprenticeship Git Workflow

1. To begin a new feature, make sure you’re on the dev branch: `git checkout dev`
2. Pull the latest version of the dev branch from Github: `git pull origin dev`
3. Create a new feature branch off of the dev branch. The name of the branch should follow this format: YOUR-INITIALS-Number-Of-Card-In-Trello. So, for example, if your name is John Jacob Jingleheimer Schmidt, and you’re working on the story in Trello whose number is 123, then you would enter: `git checkout -b JJJS-123`
  * a. When you are pairing, use the initials of both the driver and navigator in that order. So if Mary Harris is the driver, and Ellen Jones is the navigator, you’d enter: `git checkout -b MH-EJ-123`
4. Now, you can finally write the code for this feature.
5. Commit often! Remember, to commit your code, you enter: `git add --all`
And then git commit -m 'STORY NUMBER - your descriptive commit message
here.' For example: `git commit -m '123 - made the year in the footer dynamic'`
6. Regarding the content of your commit messages,
  * a. Please make sure that the commit message is descriptive . For example, “fixed bug” is not descriptive, but “fixed bug that caused the index page to freeze up on Tuesdays” is descriptive.
  * b. If your commit is taking place while you’re in the middle of a feature, but you haven’t yet completed it, start it off with WIP: (which stands for Work In Progress). For example, “WIP: Fixing bug that causes the index page to freeze up on Tuesdays.”
7. To not lose your work, always push up your latest code to Github. You’ll be pushing it up
to your feature branch on Github with: `git push origin JJJS-123` (or whatever your feature branch name is).
8. When you’ve completed your feature, you next need to pull the latest from the dev
branch and resolve all merge conflicts. Do this in several steps:
  * a. Track your feature branch against the dev branch on Github with: `git branch -u origin/dev`
  * b. Pull the latest from the dev branch on Github into your feature branch with: `git pull --rebase`
  * c. If all is good, you can skip the rest of this section. However, if you have merge conflicts, proceed with these next steps:
  * d. Sit down with the developer whose code conflicts with yours and modify the code to resolve the conflicts.
  * e. Next, enter: `git add --all`
  * f. And then: `git rebase --continue`
  * g. Repeat this process until all merge conflicts are resolved.
  * h. If at any point, you want to quit the rebase and start over, enter: `git rebase --abort`
9. Push up (again) your code to your feature branch on Github with: `git push origin JJJS-123`
10. Make a pull request on Github.
11. Let the Tech Lead know that you’ve made the pull request.
12. That’s it! :)
