# hello-github

我的第一个 GitHub 仓库，用来练习 Issue、分支和 Pull Request 的完整流程。

## 这个仓库做了什么

- 建立仓库并完成第一次提交
- 用 Issue 记录待办
- 用分支开发，用 PR 合并回主干

## 安装

无需安装，克隆即可：

```bash
git clone https://github.com/lss909/hello-github.git
cd hello-github
```

## 用法

查看当前状态和提交历史：

```bash
git status
git log --oneline
```

## 学习笔记

1. `git add` 把改动放进暂存区
2. `git commit` 把暂存区存成一个历史版本
3. `git push` 才真正上传到 GitHub

> 提交在本地，推送才叫备份。

## 常见问题

**改了文件但 `git status` 没反应？**
确认改动已保存，且文件不在 `.gitignore` 里。

**`git push` 报 rejected？**
远端有你本地没有的提交，先 `git pull` 合并再推。

**分支这么重要吗？**
重要。在分支上折腾，出了问题主干是干净的，随时可以丢弃重来。
