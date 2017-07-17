Steps to create GitHub environment on Windows.
For GUI Users:
1. Download GitHub Desktop from https://desktop.github.com/
2. Open GitHub Desktop 
3. Follow the prompts to sign in to your account.
4. Configure your user information (this only happens the first time you run the application).
5. On the right side of the screen, click "Clone or download".
6. Click "Open in Desktop". This will open GitHub Desktop.
7. Select where you’d like to save it locally under Local Path
8. Click "Clone".
9. Within GitHub Desktop, click “Brance”, then click “New Branch”.
10. In the Name field, type a meaningful name for your branch. Something like add-index-page will work nicely.
11. If you have been following the directions exactly, GitHub Desktop knows to create the new branch based on master because it is the branch you were checked out to when you clicked the “New Branch” option.
12. GitHub Desktop will automatically create your new branch and switch you to it.
13. Make sure you are checked out to the new branch you just created. You change branches by clicking the Current Branch button at the top of the application, then selecting a branch.
14. Open your preferred text editor.
15. Open the file named README.md.
16. Remove the template text that was added to the README.md when you selected your theme.
17. In the README.md file include at least the following two lines: # Hello World! and My name is GITHUB_USERNAME. Bonus points for including more information.
18. When you are finished, save your changes and close the text editor.
19. Click the changes tab in the left sidebar to see a list of the files that have been changed or added since the last commit.
20. Use the checkboxes to indicate which files should be part of the commit. In this activity, you’ll select the index.html file.
    Note: It is a good idea to group files together based on the type of changes or the file content. For example, if you fixed the same formatting issue in several documents, you should group them into one commit.
21. Type your commit message in the Summary field.
22. You will notice that GitHub Desktop has already populated the commit button with the current branch. Simply click the button to commit your changes.
23. On GitHub Desktop, click the button to sync changes. This button changes states based on the changes that have been made in your local repository and on the remote. If no other changes have been made, it will read Publish Branch.
24. In your browser, go to the ‘Pull Requests’ tab of the class repository.
25. Click ‘New pull request’.
26. Ensure the base branch (the one on the left) is master and that the compare branch (the one on the right) is the one you created on GitHub Desktop.
27. Complete the fields of the pull request.
28. On GitHub.com, navigate to the Pull Request that you just opened.
29. Scroll down and click the big green Merge Pull Request button.
30. You have created a website using GitHub Pages. You can see your newly published site at https://YOUR-USERNAME.github.io/!
31. Navigate back to GitHub Desktop.
32. Select the master branch at the top of the app.
33. Click the button that displays Fetch Origin to get an updated status for the remote repository.
34. Then click Pull Origin to retrieve the changes to your local repository.

For Command Line Users:
1. Download [Git Shell or Git Bash](https://git-scm.com/download/windows)
2. Open your terminal application.
   Type git --version to ensure Git is installed. Version 1.9.5 or :arrow_up: is :+1:. Check git-scm.com to download the latest version.
3. Type git config --global user.name "USER NAME", replacing USERNAME with your first and last name.
4. Type git config --global user.email "EMAIL", replacing EMAIL with the email account associated with your GitHub account.
5. Depending on your operating system, set the core.autocrlf.
   Windows users: Type git config --global core.autocrlf true.
   Mac & Linux users: Type git config --global core.autocrlf input.
6. Type git config --list to see your current configurations.
7. Navigate to the Code tab of the repository on GitHub.com.
8. Click "Clone or download".
9. Copy the Clone URL provided.
10. Open your command line/terminal application and cd into the directory where you would like to copy the repository. This can be anywhere in your local file system.
11. Type git clone URL. Be sure to replace URL with the Clone URL you copied in the previous step. The repository will be cloned into a new directory in this location.
12. Type cd REPOSITORY-NAME to move into the directory of the repository you just created.
13. Type git status.
14. Create a new branch with a descriptive name: git branch BRANCH-NAME.
15. Type git status to see that although you created a new branch, you are still checked out to master (as indicated by the in-line response from Git).
16. Check out to your new branch: git checkout BRANCH-NAME.
17. Type git status to verify you are now checked out to your new branch.
18. Make sure you are checked out to the new branch you just created. You change branches by clicking the "Current Branch" button at the top of the application, then selecting a branch.
19. Open your preferred text editor.
20. Save your changes and close the text editor.
21. Type git status. Remember that git status allows us to see the status of the files on our branch at any given time. Your file is listed under the heading Untracked files.
22. Type git add FILE-NAME. This adds the file to the staging area and prepares it to become part of the next commit.
23. Type git status again to see what has changed. Your file is now listed under the heading Changes to be committed. This tells us that the file is in the staging area. It also indicates this is a new file.
24. Type git commit. This tells git to collect all of the files in the staging area and commit them to version control as a single unit of work. Git will open your default text editor where you can enter the commit message.
25. Type the commit message, save and quit your editor.
       The default text editor associated with git is vi in most cases, which requires that you press the Esc key then type ":wq" to save and quit after entering your commit message.
       Alternatively, you can bypass vi altogether and enter your commit message inline with git commit -m "your message"
26. To see the history of commits, type git log.
27. Type git push -u origin BRANCH-NAME to push your commits to the remote, and set a tracking branch.
28. Enter your GitHub username and password, if prompted to do so.
29. Create a Pull Request on GitHub.
30. Fill out the body of the Pull Request with information about the changes you’re introducing.
31. On GitHub.com, navigate to the Pull Request that you just opened.
32. Scroll down and click the big green Merge Pull Request button.
33. ou have created a website using GitHub Pages. You can see your newly published site at https://YOUR-USERNAME.github.io/!
34. In your command line, type git checkout master.
35. Type git pull.

Reference:
1. [GitHub Pages from GitHub Desktop](https://services.github.com/on-demand/github-desktop/)
2. [GitHub Pages from the Command Line](https://services.github.com/on-demand/github-cli/)https://services.github.com/on-demand/github-cli/

