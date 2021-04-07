# Common problems

## Problems in Eclipse

### Error on Push: Rejected - non-fast-forward 
You need to pull first.

### Error on Push: git-receive-pack not permitted
Either your username/password are not correct, or you are not listed as a contributor for that repository (did you accept the invitation that the lieutenant sent you?)

### Error on Pull: Checkout conflict or Dirty Worktree
You have a local update that you did not commit. 
You have two options: 1) if you like your local update, you can commit it without pushing or 2) if you don't like your local update you can delete it by replacing the changed files/folders with a previous version.
Then you will be able to pull. This will maybe result in a conflict, if your colleagues changed the same lines.
After resolving the conflict, commit all changed files and push.

### The project is in Rebase state ("rebase" is written near the title of the project)
You accidentally entered a rebase procedure. To exit rebase, right click on the project name in Eclipse, Team -> Rebase -> Abort Rebase.

## Problems in the Pull Request

### Correcting the pull request
There is no need to close and reopen the pull request, you can just fix the problems and push to your repository.

### Changes outside of your package
You are changing files outside of your java package. You can see the files that you are changing in the "Files changed" tab of your pull request on the github website. This list must contain only files in your package.

You can replace them with the version from the main repository. To do that, right click on these files or folders -> Replace with -> Branch, Tag or Reference -> Remote tracking -> select the main repository -> Replace. If the files or folders do not exist in the main repository, you can simply delete them. Then commit and push to your repository. 

### Changes on hidden files
You are changing some files or folders are hidden in the Java perspective of Eclipse. You can see all the files that you are changing in the "Files changed" tab of your pull request on the github website. This list must contain only files in your package.

To see the files, go to the **Resource** perspective of Eclipse. Right click on these files or folders -> Replace with -> Branch, Tag or Reference -> Remote tracking -> select the main repository -> Replace. Then commit and push to your repository. 

### Compilation error
Your code has a compilation error (red mark in Eclipse). You can read the error message by going in the tab "Checks" of your pull request and opening the log "Java CI / build". Please fix it and commit+push again.

### Execution error
Not accepting because the code does not pass the tests. You can run the same tests on your Eclipse, they are `test/abstraction/FiliereParDefaultTest.java` and `test/presentation/FenetrePrincipaleTest.java`. To run them in Eclipse right-click on "build.xml", Run As -> Ant Build. You will see the error message in the console. Correct the error and push to your repository.

