# Fork the class repo
***
(creating your own copy on GitHub)
No one will be pushing directly to our class repo, instead each of us will be developing on our own "forks" of the class project and submitting our contribution in the form of "pull requests". If you haven't already, create a fork by...

click on the Fork icon on the top-right hand corner of this page. This should create a linked copy (aka fork) of this repo onto your account.

# clone your fork

***
## (downloading a copy of your repo locally)
Assuming you have the git CLI (command line tool) installed, open a terminal and...

cd (change directory) into the folder you want to download this project to (otherwise your terminal will default to cloning this project to your home folder).
In your forked GitHub repo page, click on the green "Code" button and copy the HTTPS git URL from there. NOTE make sure you are copying from your forked git URL page and not the class git URL from the class repo page. Then in your terminal run...

git clone YOUR_GIT_URL (replacing 'YOUR_GIT_URL' with your copied git URL).

Then navigate into the project folder, cd artware-game

# setup remote upstream
***
## (connecing your local repo to the class repo)
Assuming you've got your terminal in the artware-game project folder, the next thing we need to setup is your project's "upstream". 

Because this project was cloned from your GitHub account, git knows that this local version on your computer is associated with a "remote" (online) version on your GitHub, this version is given the name "origin" by default. 

You can list all the associated remote versions of your project by running 
`git remote -v `
which will display the names and URLs for all the remote versions. 
<img width="503" alt="Screenshot 2024-12-17 at 09 07 25" src="https://github.com/user-attachments/assets/32b4017b-7279-4b3f-98cc-f67898ab64f7" />

This will be the version that you "push" (aka upload) code to when you've made changes locally so that the rest of your collaborators (and myself) can check in on your progress and also so that you can later create Pull Requests (PRs) when you're ready to contribute your work back into the main class repo. But in order for you to "pull" (aka download and merge) changes from the class repo made by your collaborators you'll need to let git know where our project's main code lives (ie. the class repo). To do this...

run 
`git remote add upstream https://github.com/Nanocod/artware-game.git` (that's the git URL to the class repo).

Now when you run 
`git remote -v` 
you should see both your "origin" (your forked GitHub repo) as well as the "upstream" (the original class GitHub repo you just added) in your list of remote repositories. 

<img width="500" alt="Screenshot 2024-12-17 at 09 10 09" src="https://github.com/user-attachments/assets/68c79a0c-da09-49ed-9129-ed7e914e5a2e" />

Later when there are updates made to the class repo that you want to download and merge into your local repository you'll be able to run 

`git pull upstream main`

which essentially means "pull" any changes made on the "main" branch of the "upstream" repo (ie the class repo) into my local project.

<img width="547" alt="Screenshot 2024-12-17 at 09 11 07" src="https://github.com/user-attachments/assets/12d95bd7-6454-4408-aba8-be190a83ff01" />

# committing changes
***
## commit changes to update your local repository (don't push to main aka "upstream" aka [Nanocod](https://github.com/Nanocod/artware-game.git) yet)
in the terminal run `git commit -m "added Unity Project Folder`
<img width="673" alt="Screenshot 2024-12-17 at 09 17 43" src="https://github.com/user-attachments/assets/088a98fb-4135-43f6-b2b6-762be1ec2f4f" />

If you haven't yet, run `git add .` to add all untracked files

Learn more about [git add](https://github.com/git-guides/git-add)
 