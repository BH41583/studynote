---
title: Git 常用命令速查
summary: 写笔记会用到的 Git 命令精简版：日常流程、撤销恢复、常见报错与仓库专属提醒。
order: 1
pinned: true
created: '2026-12-15 07:15'
updated: '2026-12-15 07:15'
---

# Git 常用命令速查

## 1. 每天写笔记的标准流程

```powershell
cd C:\Users\31649\Desktop\studynote
python serve.py                         # 打开编辑器 http://127.0.0.1:8080/_admin/

git status                              # 看哪些文件改了
git diff                                # 看具体改了什么
git add -A                              # 把所有改动放进暂存区
git commit -m "add: 新增 XXX 笔记"       # 存一个版本
git push                                # 上传 GitHub，约 30 秒后网站自动更新
```

> `python serve.py` 只改本地；必须 `git commit` + `git push`，线上 <https://bh41583.github.io/studynote/> 才会更新。

**四个区域**：工作区（你改的文件）→ `git add` → 暂存区 → `git commit` → 本地仓库 → `git push` → GitHub（Actions 自动构建并部署 Pages）。

**提交说明前缀**：`add:` 新增 · `update:` 修改 · `fix:` 修复 · `docs:` 文档 · `chore:` 杂项

## 2. 常用命令

| 命令 | 作用 |
| --- | --- |
| `git status` | 看当前状态：改了哪些文件、是否已暂存、是否领先远程 |
| `git diff` | 看还没 `add` 的改动 |
| `git diff --staged` | 看已经 `add` 的改动 |
| `git add -A` | 暂存全部改动（含新文件、删除） |
| `git add 文件或目录` | 只暂存指定内容 |
| `git commit -m "说明"` | 把暂存的改动存为一个版本 |
| `git push` | 推送到 GitHub（会触发自动部署） |
| `git log --oneline -10` | 看最近 10 条提交历史 |
| `git show HEAD` | 看最近一次提交的具体内容 |
| `git pull` | 把远程的新改动拉到本地 |
| `git clone git@github.com-bh41583:BH41583/studynote.git` | 新电脑上第一次克隆仓库 |

## 3. 撤销与恢复

| 场景 | 命令 |
| --- | --- |
| 文件改乱了、还没 `add`，丢弃改动 | `git restore <文件>`（⚠️ 未保存改动会丢） |
| 已 `add`，想移出暂存区（保留文件改动） | `git restore --staged <文件>` |
| 刚 commit 发现说明写错（未 push） | `git commit --amend -m "新说明"` |
| 撤销最近一次 commit，但保留文件改动 | `git reset --soft HEAD~1` |
| 误删已提交的文件 | `git restore <文件>` |
| 误删且已 commit | `git restore --source=HEAD~1 -- <文件>`，然后正常 add / commit |
| 已 push 的提交想撤回 | `git revert <提交编号>`，再 `git push`（安全，保留历史） |
| 看某文件的旧版本 | `git log --oneline -- <文件>` 找编号，`git show <编号>:<文件路径>` |

> ❌ 不要随便用：`git reset --hard`（丢全部未提交改动）、`git push --force`。拿不准先问。

## 4. 常见报错

| 现象 | 原因与解决 |
| --- | --- |
| `fatal: not a git repository` | 不在仓库目录，先 `cd C:\Users\31649\Desktop\studynote` |
| `Permission denied (publickey)` | remote 不正确；`git remote -v` 应为 `git@github.com-bh41583:BH41583/studynote.git` |
| `! [rejected] ... (fetch first)` | 远程有新提交（比如网页上改过）；先 `git pull --rebase` 再 `git push` |
| `nothing to commit, working tree clean` | 没有改动 / 忘了保存 / 改的是被忽略的 `docs/` |
| `Your branch is ahead of 'origin/main' by 1 commit` | 已 commit 未 push，执行 `git push` |
| `warning: LF will be replaced by CRLF` | Windows 换行符提示，无害可忽略 |
| pull 后文件出现 `<<<<<<<` `=======` `>>>>>>>` | 冲突：删掉标记行、保留想要的内容 → `git add <文件>` → `git commit` → `git push` |

## 5. 本仓库专属提醒

- 远程叫 `origin`，地址 `git@github.com-bh41583:BH41583/studynote.git`，用 BH41583 的 SSH key；**和 `gh` 当前登录哪个账号无关**。
- `gh` 操作 BH41583 前先切换：`gh auth switch --user BH41583`；看部署：`gh run list -R BH41583/studynote -L 3`。
- `docs/` 是 `build.py` 生成的产物，已被 `.gitignore` 忽略，不用提交。
- 编辑器上传的图片自动存到 `static/images/uploads/`，`git add -A` 会一起提交。
- 在 GitHub 网页直接改过文件后，本地先 `git pull` 再继续写，否则 push 会被拒绝。
- 提交作者显示为 `Liu Zhenxuan <3164940967@bupt.edu.cn>`；介意公开邮箱可以改成 GitHub 隐私邮箱。
