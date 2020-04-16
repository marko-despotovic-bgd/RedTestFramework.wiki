# **Welcome to the RedTestFramework guides page!**

## Synchronizing local directory with the remote repository

### Creating a remot repository on Github

1. Login to your Github account. 

2. At the top right of any Github page, you should see a '+' icon. Click that, then select 'New Repository'. 

3. Give your repository a name - ideally the same name as your local project. For example, if your local project's folder is called 'RED', name Github repository 'RED' as well.

4. Click 'Create Repository'.

5. Copy current URL (Should be alike https://github.com/username/project-name and append .git at the end, so finally - `https://github.com/username/project-name.git`)

### Synchronizing local with remote repo

1. Using your terminal/command line, get inside the folder where your project files are kept: 
  `cd /path/to/my/project`. 

2. Check if `git` is already initialized: `git status`

  If you get this error message: `fatal: Not a git repository (or any of the parent directories): .git`, that means the folder you are currently in is not being tracked by `git`. In that case, initialize `git` inside your project folder by typing `git init`.

  If you get another error message, read carefully what it says.

3.  Type `git add .` to add all of the relevant files.
You’ll probably want to create a .gitignore file right away, to indicate all of the files you don’t want to track. Use `git add .gitignore`, too.

4. Type `git commit -m "Initial commit"`.

5. In your terminal/command line, type `git remote add github [copied web address]` 

  Example: `git remote add github https://github.com/username/project-name.git `

6. Type `git remote -v`

7. Push your branch to Github: `git push -f github master`

8. Refresh your Github repository view. All files should be added.

### Voila! You are all set and ready!

