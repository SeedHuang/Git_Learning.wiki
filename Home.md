> 这里会记录一些我在学习git 过程中的笔记，纯粹补差而已

## 回滚与撤销
> 再说回滚与撤销的时候，所有的commit都来自于`git log`命令

### reset 回滚提交
> 比如提交了1，2，3，4，5，6, 如果你reset到了3，那么4，5，6的提交都没有了，只剩下，1，2，3，非常简单粗暴，且有效的方法，像建筑工地推到重修一样。

#### 回滚分之到上一次提交
```
git reset HEAD^
```

#### 回滚分之到上上一次提交，OMG
```
git reset HEAD^^
```

#### 单独回滚一个文件 
```
git reset ## commitid filename
```

#### 硬回滚到某一个版本
```
git rest --hard ##commitid
```

> 需要注意的一点事，每当你是用reset命令，你就会发现提交的时候git会提示你比远程分支落后了xxx个提交，需要你运行git pull，但这样一来，等于你又要和远程仓库的版本一致了，所以遇到这个种情况最好的解决方式就是`git push origin #分支名称 -f` -f就是force的意思😂😂😂😂😂，这两个命令是标配啊。

### revert
> 撤销提交，比如你提交了1，2，3，4，5，6，你撤销了3，只有3没有了，剩下1，2，4，5，6，像手术刀一样精准的操作，但是要顾及的东西比较多，特别覆盖了多次的提交之后，想要撤销某一次提交，涉及的内容就比较多，需要对修改的上下文非常了解，所以比较容易出错。

#### 撤销一次提交
```
git revert #commit
```

#### 撤销一个master分支上倒数第二次的提交
```
git revert master~2
```

#### 撤销master分支上倒数第五次和倒数第三次的提交
```
git revert master~5 master~3 
```
意思就是说你提交了1，2，3，4，5，6，7，执行了这个命令之后3， 5就被撤销了，就只剩下1，2，4，6，7

> 很多情况下git revert 会造成conflict，除非你revert的提交是一个之后从那次提交之后就没有任何人在上面修改并提交。revert会自动产生产生一commit，但是你也可以通过添加 -n的命令来组织默认提交的行为，如果你没有提交的话，接下来的撤销就很简单，把提交进入暂存区的文件`git reset HEAD --`就可以了 --后面跟文件名就是reset具体文件，如果没有的话，就是撤销全部，然后，在checkout文件，返回最初状态即可。


## rebase
经过学习之后，对于rebase终于有了一点了解，rebase，中文艺名是变基，额，不要在意细节，反正我是钢筋一样的男人，举个例子

我们先创建一个原始的master分支，在上面添加一个index.js，然后commit，然后基于这个提交创建一个新的分支dev1`git checkout -b dev1`,这个时候，两者的基线是一样的，于是我为了显示效果，在master上直接添加并且提交了一个2nd.js,乖的小朋友千万不要在master上直接编写哦，然后在dev1上也创建一个新的js文件，3rd.js，然后提交;接下来我们来看一下效果：
![gitmasterinit](https://github.com/SeedHuang/myscreenshot/blob/master/gitlearning/1.png?raw=true)
从此，否则master和dev1两个分支的基线就不会一致了。
接下来，我们再需要把dev1合并到master上去，很简单，通过`merge`命令
```
git checkout master
git merge dev1
```
再来让我们看下结果
![merge dev](https://github.com/SeedHuang/myscreenshot/blob/master/gitlearning/2.png?raw=true)
可以很清楚的看到，这个merge操作在master上产生了一个新的节点，叫"Merge branch dev1"，而不是原本的"add 3rd.js"，同时也可以看到，这个merge的动作是有master执行的，如果你在merge之前不先和master节点进行merge一边的话，这一次的merge很有可能产生一次conflict，当然这个不是重点。
再让我我们看看在dev1上面rebase后，在合并到master上面会发生什么
![rebase master](https://github.com/SeedHuang/myscreenshot/blob/master/gitlearning/3.png?raw=true)
神奇的事情发生了master和dev两条分支的提交记录变成一条，并没有其他分支强行插入的迹象，红色分支，显然，这让提交的先后顺序变得更加可读，pull和merge显然达不到这样的效果, 然后也没有产生额外的commit，只是把master中"add 2nd.js"的那次提交获取过来，两者基线保持一致

![rebase comment](https://github.com/SeedHuang/myscreenshot/blob/master/gitlearning/4.png?raw=true)

然后我们再看看master合并dev1，会产生什么养的效果
首先checkout到master，我们查看以下我们的文件有没有多一个3rd.js，和原来一样还是只有index.js，2nd.js，接下来我们来merge dev1，

![rebase comment](https://github.com/SeedHuang/myscreenshot/blob/master/gitlearning/5.png?raw=true)

同样没有产生新的提交记录，简直完美

所以我们来总结一下rebase的好处
- 提交轨迹清晰，不会产生复杂的提交线路
- 不会产生额外的提交记录，所有的提交都是当时提交信息

有时候我们会发现我们提交的时候需要有很多开发时的提交信息，这样让开发的过程影响整体的feature轨迹的查看
有三种方法可以解决这个额问题，
git commit --amend -am "commit msg"
git merge --squash 

第三种是
git rebase -i HEAD~2
这个稍微麻烦一点
![rebase comment](https://github.com/SeedHuang/myscreenshot/blob/master/gitlearning/6.png?raw=true)
将pick改成squash，第二个，或者说第一个之后的commit都会合入第一个commit
然后保存vim，然后会提示你填写新的提交信息，这样就将多次提交合并成一次了


