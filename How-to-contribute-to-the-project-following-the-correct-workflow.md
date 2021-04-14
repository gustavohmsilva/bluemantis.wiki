## The Pull-Request Workflow for Code Contribution
### The workflow for contributing code can seem daunting at first.

The workflow for contributing code can seem daunting at first. The most important thing to remember is to follow the patterns and standards outlined by the project you are working on (as we have already discussed). The general workflow that GitHub supports is fairly simple.

1. Fork the target repo to your own account.
2. Clone the repo to your local machine.
3. Check out a new "topic branch" and make changes.
4. Push your topic branch to your fork.
5. Use the diff viewer on GitHub to create a pull request via a discussion.
6. Make any requested changes.   

The pull request is then merged (usually into the master branch) and the topic branch is deleted from the upstream (target) repo.
Within this workflow, you may see many variations for any given project. For instance, the naming conventions for topic branches vary. Some projects use conventions like bug_345, where 345 is the ID # of a GitHub issue that has been filed. Some projects prefer shorter commit messages than others. Here is a series of commands that would complete the workflow above.

### Step 1: Forking
Fork the repo on GitHub.com

![github header](https://i.imgur.com/NNzo3Of.png)

### Step 2: Cloning
Clone the repo using the URL in the right sidebar:

`git clone git@github.com:jcutrell/jquery.git`

![clone_url](https://i.imgur.com/I5rVg30.png)

### Step 3: Adding the Upstream Remote   
Change into the cloned directory and then at this point, you can add the upstream remote:

`cd REPO`   
`git remote add upstream git@github.REPO/REPO.git`

This will now allow you to pull in changes from the source locally and merge them, like so:

`git fetch upstream`   
`git merge upstream/master`

### Step 4: Checking Out a Topic Branch   
However, before you make your own changes, checkout a topic branch:

`git checkout -b improve_something_cool`

### Step 5: Committing   
Now, you can make your changes, and create a commit that tracks just those changes.

`git commit -am "something really cool."`

### Step 6: Pushing   
Next, you'll push this topic branch to your own fork of the project.


`git push origin improve_something_cool`

### Step 7: Creating a Pull Request
Finally, you will create a pull request. First, go to your fork of the repo. You might see a "your recently pushed branches", and if so, you can choose "Compare and Pull Request". Otherwise, you can select your branch from the dropdown, and subsequently click "Pull Request" or "Compare" at the top right of the repo section.

![compare_pull_request](https://i.imgur.com/K7pZBom.png)

_Creating a pull request via the Compare and Pull Request button._

![switch branches](https://i.imgur.com/hArNcjM.png)

_Creating a pull request via the branch dropdown menu._   
Either of these will take you to a page where you can create a pull request and comment on the request. This page also includes a visualization of the changes you made. This makes it easy for the project administrator to see what you have done and make easier decisions about whether it is appropriate to merge your commit. If they have questions, they can ask them in the comments; they may also ask you to clean up your pull request and resubmit, and subsequently close the pull request.

* Content extracted from [How to Collaborate On Github](https://code.tutsplus.com/tutorials/how-to-collaborate-on-github--net-34267)