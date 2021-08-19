# git workflow

1. checkout to dev and pull latest changes

2. create feature branch from dev branch

3. write code, commit frequently, push changes to remote

4. create pull request

5. review pull request, request changes if necessar and implement requested changes

6. merge to dev

7. delete branch

### ressources
If your knew to git here are some good ressources to get to know the basics:

Git basics: https://www.freecodecamp.org/news/learn-the-basics-of-git-in-under-10-minutes-da548267cc91/

Git basics: https://www.youtube.com/watch?v=IHaTbJPdB-s](https://www.youtube.com/watch?v=IHaTbJPdB-s

Git workflow explained: https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow
Guide to pull requests: https://www.atlassian.com/blog/git/written-unwritten-guide-pull-requests

# pull request checklist

- [ ] code formatted?
- [ ] unnecessary comments removed?
- [ ] printout statements removed?
- [ ] If you made backend changes: Did all tests have passed? Do you need to adjust some tests or write knew ones?
- [ ] If you made frontend changes: Did you test the UI on different devices/ browsers (firefox, chrom, Safari, different smartphone sizes)
- [ ] Is your code easy to understand or do you need to insert some comments?
- [ ] explain the issue for the reviewer and your steps to solve the issue => makes it a lot more easy for the reviewer
- [ ] label your pull request (frontend/ backend/ testing/ styling/ sql/...)

# pull request review

### Ressources:

How to do a review in github: https://docs.github.com/en/github/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/reviewing-proposed-changes-in-a-pull-request
### pull request review practice
- Bevor starting a knew ticket you have to look at the current opened pull requests and decide with the help of the labels what you can do (If later you feel like this is to complicated for you that's no problem you can always add a reviewer later)
- pick out a pull request and assign yourself so that no two people work on the same ticket
- pull remote branch and test it local
- review line by line ([best in the github webpage](https://docs.github.com/en/github/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/reviewing-proposed-changes-in-a-pull-request)) and add comments if necessary
- If you have problems to understand the code there are 3 steps to get help
  - ask the author => add a comment to the line(s) you don't understand (maybe this is a sign that the code is written to complicated and there is a better way)
  - If you feel like you have bigger understanding problems and it's not just about specific lines and more about the general logic begind ask for a code walkthrough with the author of the pull request
  - if you (and the author) are still unsure and don't want to merge yet you can ask for a second reviewer, ask for help on dicord to adress everyone
* If everything looks fine and tests have passed/ requested changes have been made the reviewer merges the branch with dev
* If you have questions/ problems that you want to assign for everybody ask on discord and add a link to the pull request, if you have small questions that the author can answer ask directly on github to keep the conversation at one place

### pull request review checklist

- [ ] Do all tests work?
- [ ] Do we need additional tests?
- [ ] Is there double code?
- [ ] All unnecessary comments removed? For example left printouts
- [ ] Do the names make sense/ are intuitive, easy to understand?
- [ ] Are there enough comments inline with the code?
- [ ] Can anything be simplified?
- [ ] test the feature local 
- [ ] test also different browsers (firefox, chrom, Safari, different smartphone sizes) for ui bugs

ps. If you have any suggestions/ ideas to make this process better/ additional ressource links just edit the file and add it directly or ask on discord.