# How to use git and github in our project?

### 1. Pirey/ve create a project repository, This is our public repository.
### 2. Other members use their account **Fork** this repository in github.
### 3. clone repository of yourselves to your local computer:
``git clone 'here is the URL of your repository'`` url has no quotation: ' '.
### 4. Add remote upstream repository, which is our public repository:
```
git remote add upstream 'public repository url'
```
Check if it is there:
``git remote -v``
It should be like this:
```
origin	https://github.com/HanfordWu/Project-341.git (fetch)
origin	https://github.com/HanfordWu/Project-341.git (push)
upstream	https://github.com/Pirey96/Project-341.git (fetch)
upstream	https://github.com/Pirey96/Project-341.git (push)
```
First two is your github repository, later two is our public github repository.

### 5. Fetch files from upstream repository:
``git fetch upstream``
Now upstream repository comes to your computer.
Merge upstrem/master to your master branch:
```
git checkout master  //This command switch to your master.
```
Merge upstream/master branch to your master branch:
```
merge --no-ff upstream/master
```
Now your master branch is the latest public master branch. You can push it to your github repository :
```
git add --all
git commit -m 'updating from upstream repository'
git push -u origin master
```
You should update your repository from public repository by above steps when public master got changed, so that when you finish your job, you can check if your job works under latest project version.

### 6. Now create your own branch for specific task, for example: "feature-name":
``git branch feature-name``
Switch to new branch:
``git checkout feature-name``
Now you start your job. When you are done, make sure you are under your branch:
``git branch`` ---The branch you are working on will have a *
or use ``git status``---This will tell you which branch you are on.
Then add and commit your change to your repository:
```
git add --all
git commit -m 'some necessary message'
```
Then merge your feature branch to your master (your master branch should be the latest version of our public repository):
```
git checkout master
git rebase feature-name
```
to check if any conflict, if yes, resolve conflict and make sure your feature also works.

### 7. After solve all the conflicts, push your branch to your github repository:
```
git push -u origin master
```
 then you can start a 'pull request' for this branch, asking teammates to review your new code, if pass, your repository will update public repository. (At this time, everyone should do step 5 to update their own master branch).
Don't wait for a long time or a lot of code to do 'pull request', because reviewing you code is gonna be tough. Once you've done one feature or one page, you should do 'pull request'.

### 8. After finish each sprint, Pirey should give this master branch a 'tag':
```
git checkout master
git tag v1.0
git push origin --tags
```

