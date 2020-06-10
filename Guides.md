## Synchronizing local directory with the remote repository

### Creating a remote repository on Github

1. Login to your Github account. 

2. At the top right of any Github page, you should see a '+' icon. Click that, then select 'New Repository'. 

3. Give your repository a name - ideally the same name as your local project. For example, if your local project's folder is called 'RED', name Github repository 'RED' as well.

4. Click 'Create Repository'.

5. Copy current URL (Should be alike https://github.com/username/project-name and append .git at the end, so finally - `https://github.com/username/project-name.git`)

### Synchronizing local with the remote repo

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
--- 

## Selenium Grid set-up:

1. Download and install JDK on both hub and node(s) from https://www.oracle.com/java/technologies/javase-downloads.html
2. Pick up a machine to serve as a Selenium hub and download a Selenium server from https://www.selenium.dev/downloads/
3. Create a folder SeleniumGrid on the C drive and move the downloaded jar file into it
4. Repeat the entire process on the node machine (download, create a folder, move)
5. Add the folder to the environment Path variable (while here, check if JAVA_HOME is set properly)
6. Create a hubConfig.json file in the SeleniumGrid folder (you can find it in git repo)
7. Start hub by opening a command prompt in SeleniumGrid folder and executing the command:  `java -jar selenium-server-standalone-3.141.59.jar -role hub –hubConfig hubConfig.json` (or simply double-click start_selenium_grid_hub.bat)
8. Go to the node machine and add the SeleniumGrid folder to the Path variable
9. Download web drivers for Chrome, Firefox, and Edge browsers and store it to the SeleniumGrid folder (https://github.com/mozilla/geckodriver/releases, https://sites.google.com/a/chromium.org/chromedriver/downloads, https://selenium-release.storage.googleapis.com/index.html)
10. Create a new nodeCofnig.json file and store it to SeleniumGrid folder (also part of project artifacts)
11. Start node by opening command prompt in SeleniumGrid folder and executing the command: `java -Dwebdriver.chrome.driver="chromedriver.exe" -Dwebdriver.ie.driver="IEDriverServer.exe" -Dwebdriver.gecko.driver="geckodriver.exe" -jar selenium-server-standalone-3.141.59.jar -role node -nodeConfig nodeConfig.json` (or simply double-click start_selenium_grid_node.bat)
12. Go back to the hub machine and refresh the http://localhost:4444/grid/console address