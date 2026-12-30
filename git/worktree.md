# worktree
{docsify-updated}

Git Worktree 是 Git 提供的一种机制，允许同一个 Git 仓库同时拥有多个工作目录，每个目录可以检出不同的分支。传统 Git 是一个仓库对应一个工作目录，而 Git Worktree 可以让一个仓库拥有多个工作目录。

以前你要开发3个 feature，可能需要基于 develop 新建三个 feature 分支，然后切换到不同的分支进行开发，但是这样就导致了多个分支的切换，非常麻烦。而使用 worktree 就可以避免这个问题。
可以新建三个不同的 worktree，每个 worktree 都是一个独立的目录，互不影响，这样就可以在不同的 worktree 中开发不同的 feature，而不需要在不同的分支中切换。

```
git worktree add ../project-payment -b feature/payment
```
- `../project-payment`：新工作目录
- `-b feature/payment`：创建新分支
- 新目录自动检出该分支

创建已有分支的 Worktree: `git worktree add ../project-bugfix bugfix/login`

`git worktree list` : 查看所有 Worktree
`git worktree remove ../project-payment` : 删除 Worktree
`git branch --show-current` : 查看当前所在的分支
`git worktree prune`: 清楚没有关联的 Worktree

worktree 代码的提交与普通的提交一样：
```
git status
git add .
git commit -m "feat: implement payment"
```
这样当前 worktree 的更改就已经提交到关联的分支了。

**注意事项：**
- 未提交的修改不能直接通过 `git merge` 合并，需要先提交。
- Worktree 之间的文件修改不会自动同步，但提交后其他 Worktree 可以看到这些提交。
- 同一个本地分支不能同时被多个 Worktree 正常检出，因此不要尝试在另一个 Worktree 直接 checkout 已被占用的分支。