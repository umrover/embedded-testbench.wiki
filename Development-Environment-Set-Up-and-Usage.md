This is an explanation of how to set up and use the embedded-testbench repository. \
This repo is to be used for any sort of embedded test scripts or tutorials

## Table of contents 
1. [Set Up](#setup)
2. [Usage](#usage) 

### Set Up <a name='setup'></a>
Open up a terminal on your computer and clone this repository \
`$ git clone https://github.com/umrover/embedded-testbench/` 

Any time you want to contribute to this repository you must do so first in your own branch. \
To create a branch, make sure you are in the embedded-testbench repository on your computer \
`$ pwd` \
embedded-testbench should show up \
To create your own branch \
`$ git checkout -b <branch_name>` \
This will create and automatically check you out to this branch \
`$ git branch` \
will list all the branches of the repository as well as the one you are in bold 

Push this new branch to github \
`$ git commit -am "created <branch_name> branch for <purpose of branch>"` \
`$ git push origin <branch name>`

### Usage <a name='usage'></a>

#### General 
To make changes to your code, make sure you are always in the branch you are working on \
`$ git branch` \
displays all the branches of the repo, your feature branch should be bolded, if not switch to the branch \
`$ git checkout <branch-name>`

Once you are finished making changes to your code, commit and push them to github \
`$ git commit -am" <meaningful message>"` \
`$ git push origin <branch-name>`

#### Tutorials 
Make your tutorial implementation branch an offshoot of the tutorial branch \
`$ git checkout tutorials` \
`$ git checkout -b <name>-<board>-tutorial`

#### Adding To The Wiki 
In order to add to the embedded-testbench wiki, you must have write access to the repo (contact the ESW subteam lead if you don't) 

Go to the wiki tab and in the upper right hand corner press either the Edit and New Page buttons to begin making changes. \
The wiki is written in markdown. [Here](https://www.markdownguide.org/cheat-sheet/) is a common markdown resource we use on ESW. \
For adding images, you will need to make a folder in the repo with the image file in it, and link that in the wiki page as you \
with any other image in markdown. 

#### Merging Your Branch with Master 
This should not ever be done independently \
`$ git checkout master` \
`$ git merge <branch-name>` \
In the unlikely event that there are merge conflicts, go in and fix these manually, and commit the changes to finish the merge 





