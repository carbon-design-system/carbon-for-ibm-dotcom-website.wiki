# Website edits via Terminal

### Only need to be done once:

- Install Git 
		- Recommended: download Xcode
		- Get binary installer: https://git-scm.com/downloads
		- https://www.atlassian.com/git/tutorials/install-git\
		- Check `git --version` 
		- `git config --global user.name "username"`
		- `git config --global user.email "user@email.com"`
		- Setup SSH key:
		- https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent

- Install Node 
		- https://nodejs.org/en/
		- Check `npm -v`

- Install Yarn
		- https://classic.yarnpkg.com/en/docs/install/#mac-stable
		- Check `yarn --version`


### Terminal common commands

`ls` list
`cd **` change directory 
`cd ../` for going back up 1 level
`cd` sends back to root (user folder) 
`mkdir` make directory
`control+C` to exit or cancel what's running

### Working with Carbon for IBM.com Website repo 

1. `git clone https://github.com/carbon-design-system/carbon-for-ibm-dotcom-website.git` 

2. `cd carbon-for-ibm-dotcom-website`

3. `yarn` to install dependencies

4. `yarn dev` to start local build

### Every day process things: 

To make a new branch: 
`git checkout -b branch-name`

To checkout an existing branch: 
`git checkout branch-name` 

To see list of branches
`git branch`

To see status of current branch compared against upstream
`git status`

Add all current branch's changes to staging
`git add .`

Commit to staging changes with a descriptive message
`git commit -m "..."`

Upload staging to git 
`git push`

After `git push`, your local changes will be uploaded to server, and you can go to Github web interface to make a PR.


### Useful troubleshooting tips

- Delete `node module` and rerun `yarn` 
- Delete entire folder and `git clone` again
