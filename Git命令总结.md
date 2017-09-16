## **常用**
git init                    git 初始化

git clone https://github.com/wsxx111/thisStudy.git   从远端拉下来
 
git status                  查看跟踪状态

git status -s              （喜爱简介版本）

git add readme.txt          添加到暂存区

git commit -m '新提交'          从暂存区到提交到库存

git commit -am'新提交'         直接略add过暂存区，提交到库存  （书上不怎么推荐）


### 查看
git remote   查看远端仓库名

git remote -v  查看远端仓库名

git remote show origin 查看本地和远端分支信息


### 日志

git  log             查看日志

git log -3           查看前3条日志 （分支下的记录，不是所有的）

git log -s -2         （简单版）

git log  --graph      左边有分支图

git log  --pretty=oneline    版本号一目了然


### 分支

git  branch          查看本地分支

git branch -r        查看远程分支

git branch -a        查看本地和远程分支

git branch dev    新建未存在的分支dev

git branch -d test         删除分支test

git branch -D test     当上面提示：分支有没有合并到当前分支的内容，没法删除时
就需要强制删除了，这个就是强制删除

git push --delete origin  test   删除远端分支test


git checkout test         切换到已存在的分支test上

git checkout -b test       新建并切换test分支上


### 撤销


git reset --hard       撤销修改 到未修改的干净状态

git reset --hard  head  与上面一样(对未add命令的和已add未commit的撤销到未add的未修改干净状态)

git reset --hard 34csdds     撤销到某个版本

git reset --hard  head^      撤销到未修改的干净状态的上一个提交版本

git reset --hard  head^^     撤销到未修改的干净状态的上两个提交版本

git reset --hard  head~4      撤销到未修改的干净状态的上四个提交版本

git checkout --   readme.txt （对未add但修改了，撤销到未修改，对已经add又修改了，撤销到未修改已add状态）
去掉 -- 也是一样的（git  checkout  readme.txt），但建议带着 避免与切换分支产生分歧就不好了

git reset  （等于   git reset --soft）
或者git reset head  把add暂存区里面的给撤回到未add的工作区中，注意，只是改变状态，没有改变文件里面的内容，而chekout --改变的是内容，不涉及状态

git reset --hard 

或者git reset --hard head   这个是回复到未修改的工作区，即未add的工作区中，和上面 git reset 还是不一样的，git reset 默认是git reset --soft



### 合并

git merge test     把test分支合并到当前分支 （合并前记得切换好分支）
git merge -no-ff -m '提交合并'
git rebase master   衍合


### 区别

git diff   当前工作区 与 暂存区 比较  显示add之后的变化

git diff  --cached

或者 git diff --staged  
是比较的暂存区与库存head的 ，显示的是如果要commit后，提交的新变化

git diff  head 显示的是当前改变 与库存head的变化，包括 add的和add之后的改变 的汇总



### 关联、拉取、推送
git clone https://github.com/wsxx111/thisStudy.git   从远端拉下来（从远端到本地的一种关联）

git remote add origin  https://github.com/wsxx111/GGG.git  本地建立一个远端的仓库关联 
注意地址要对，可以在github先建一个GGG仓库  （从本地到远端的一种关联）



git pull origin  master   拉取远端到本地，并与本地的东西合并

git fetch  origin  master   拉取远端到本地，不合并


git push -u origin dev       把当前的分支与远段的dev分支关联，一般用于首次推送

或者
git push --set-upstream origin dev    这个也可以
之后的推送就可以使用 git push 就行了，同时更新的时候也可以git pull 或者 git fetch 就行了，因为已经关联了。

git push  origin  dev       通用的推送，把当前分支推送到远端的dev分支


也可以 

git branch --set-upstream  dev  origin/dev   实现本地和远端的分支关联

### 其他

git stash
git stashlist
git stash apply
git stash pop


git merge test
如果有冲突，想撤销就
git reset --hard或者 git reset --hard head 就能还原到未合并前

git  log --pretty=oneline -4

git reflog
git reset HEAD readme.txt
git rm test.txt

git  remote 列出远端的所有分支
git remote -v  列出远端的地址

git branch -D feature-vulcan  丢弃?一个没有被合并过的分
git merge --no-ff -m "merged bug fix 101" issue-101

git  remote add origin git@github.com:michaelliao/learngit.git
git  remote rm   dd
git  remote show origin


git push -u origin master  第一次推送master分?支的所有内容
git push origin dev

git checkout -b dev origin/dev  创建远程origin的dev分?支到本地

git  fetch origin

git branch --set-upstream dev origin/dev没有指定本地dev分?支与远程origin/dev分?支的链接
git pull

git tag v1.0
git tag
git show v0.9
git tag -d v0.1删除?一个本地标签
git push origin v1.0推送?一个本地标签
git push origin --tags?一次性推送全部尚未推送到远程的本地标签






