# my-first-repo

我的第一个 GitHub 仓库，用来练习 git 与 GitHub 的基础操作。

## 快速开始

```bash
git clone git@github.com:Bluesky1982-OSS/my-first-repo.git
cd my-first-repo
```

## 常用命令

| 命令 | 作用 |
| --- | --- |
| `git status` | 查看改动状态 |
| `git add <file>` | 加入暂存区 |
| `git commit -m "..."` | 提交一次快照 |
| `git push` / `git pull` | 推送 / 拉取远程 |
| `git log --oneline` | 查看提交历史 |
| `git switch -c feat-x` | 新建并切换分支 |

## 约定

- 默认分支：`main`
- 改动先开分支，再通过 Pull request 合并
- 密钥、`.env` 等一律不提交（见 `.gitignore`）

## 概念速记

Repository（仓库）= 项目文件 + 完整修改历史；Commit（提交）= 一次带说明的快照；
Branch（分支）= 平行开发线；Remote（远程）= GitHub 上那份副本，惯例叫 `origin`；
Pull request = 请求把分支合进主分支并接受评审。
