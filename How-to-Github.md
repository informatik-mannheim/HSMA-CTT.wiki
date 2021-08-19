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

# pull request checklist

- [ ] code formatted?
- [ ] unnecessary comments removed?
- [ ] printout statements removed?
- [ ] If you made backend changes: Did all test have passed? Do you need to adjust some tests or write knew ones?
- [ ] If you made frontend changes: did you test the UI on different devices/ browser (firefox, chrom, iphone, android phone)?
- [ ] Is your code easy to understand or do you need to insert some comments?
# pull request review
### pull request review practice
* bevor neues ticket angefangen wird offene pull requests anschauen, anhand label raussuchen was man sich zutraut
* sich selbst als reviewer assignen
* label your pull request (frontend/ backend/ testing/ styling/ sql/...)
*  wenn größere Logik probleme beim Nachvollziehen ⇒ Code walkthrough und gegenfalls weiteren reviewer hinzufügen wenn man sich vor mergen noch unsicher ist
* bei größeren Problemen, z.B. Merge conflicts in Discord nachfragen ansonsten in Github kommentieren

### review checklist

- [ ] do all tests work
- [ ] do we need additional tests
- [ ] double code
- [ ] all unnecessary comments removed for example left printouts
- [ ] do names make sense/ are intuitive
- [ ] Are the naming conventions appropriate?
- [ ] Are there enough comments inline with the code?
- [ ] can anything be simplified
- [ ] test ui ⇒ different devices ⇒ any bugs 
- [ ] test also different browsers, sizes for ui bugs