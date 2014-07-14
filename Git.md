A good book for git beginners: [GettingGoodWithGit - PDF](http://ba-server.com/resources/GettingGoodWithGit.pdf)

Git flow: [http://nvie.com/posts/a-successful-git-branching-model/](http://nvie.com/posts/a-successful-git-branching-model/)

Git caret and tilde: [Paul Boxley](http://www.paulboxley.com/blog/2011/06/git-caret-and-tilde)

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

// Making quicker commit
git commit -am 'this is the commit message'
git commit --all --message='this is the commit message'
```

**Amending Previous Commit** _(Quoted from : GettingGoodWithGit book)_

Let’s say you’ve made a commit… and, right after you do, you realize that you forgot to stage a few changes in another file. Or, you forgot to add a new file to the staging area. Now is the time to use **git commit’s --amend flag**. Here’s how it works: after the erroneous commit, **move whatever changes you forgot to make to the staging area** (with **git add** command). Then, run this:
```
git commit --amend
```
What this does is add the content of the **staging area** to the **latest commit**. You’ll then be asked for a commit message. This commit and its message will override the erroneous commit, so all that you see is the edited commit.

![amend image](https://drive.google.com/uc?id=0B926PQMmI6vkSWFGbXNvMjBBdGM)

Above image is an example screenshot of amending commit message.

**Another way to undo the lastest commit and redo with correct one**
```
$ git commit -am 'error commit message'  <--- (1)
$ git reset --soft HEAD^                 <--- (2)
$ edit                                   <--- (3)
$ git commit -a -c ORIG_HEAD             <--- (4)
```

1. You just commit an incomplete commit
2. This is most often done when you remembered what you just committed is incomplete, or you misspelled your commit message, or both. **Leaves working tree as it was before "reset"**.
3. Make corrections to working tree files.
4. "reset" copies the old head to .git/ORIG_HEAD; redo the commit by starting with its log message. If you do not need to edit the message further, you can give -C option instead.

***

### Undo a specific commit

Use **git revert** to revert some existing commits.

```
git revert HEAD^  <--- (1)

git revert HEAD   <--- (2)
```
1. Revert changes done by parent commit of the latest commit (a commit before HEAD).
2. Revert changes done by the latest commit. Also a new commit created.

![git revert image](https://drive.google.com/uc?id=0B926PQMmI6vkeFZnZzBnalBGZEE)

Above image is an example of git revert command asking for new commit message.

