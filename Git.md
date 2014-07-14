A good book for git beginners: [GettingGoodWithGit - PDF](http://ba-server.com/resources/GettingGoodWithGit.pdf)

Git flow: [http://nvie.com/posts/a-successful-git-branching-model/](http://nvie.com/posts/a-successful-git-branching-model/)

### Useful commands
**Configure name and email fist thing after git installation.**
```
git config --global user.name "your name"
git config --global user.email "your_email@domain.com"
```


**Start a new git project.**
```
git init project1
cd project1
```
   _create a file name file1.txt_
```
git add file1.txt
git commit -m"First commit"
```

**Amending Previous Commit** _(Quoted from : GettingGoodWithGit book)_

Let’s say you’ve made a commit… and, right after you do, you realize that you forgot to stage a few changes in another file. Or, you forgot to add a new file to the staging area. Now is the time to use **git commit’s --amend flag**. Here’s how it works: after the erroneous commit, **move whatever changes you forgot to make to the staging area** (with **git add** command). Then, run this:
```
git commit --amend
```
What this does is add the content of the **staging area** to the **latest commit**. You’ll then be asked for a commit message. This commit and its message will override the erroneous commit, so all that you see is the edited commit.

![amend image](https://drive.google.com/uc?id=0B926PQMmI6vkSWFGbXNvMjBBdGM)

Above image is an example screenshot of amending commit message.

***

### Undo a specific commit
_will be update_