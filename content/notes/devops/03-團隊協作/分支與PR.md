---
title: 1 觀念：分支與 PR，小組怎麼共用一個 repo
author: 24in
date: 2026-12-14
tags: [git, github, 協作, 課程筆記]
---
> 一句話：每個人在自己的分支上改，做好後發 PR 請大家審查，通過了才合併進 main。

圖的下半部（B）就是這篇：

![[L03-誰看得到與小組協作.png]]

## 為什麼需要
小組專題會有好幾個人 commit 到同一個 repo。如果大家都直接改 main，很容易蓋掉別人的東西，也很難知道是誰改了什麼。PR 讓每次修改都先被看過，也先被自動檢查。

用交報告比喻：
- **main**：全組最終定稿的報告
- **分支**：自己複製一份草稿來改，不會動到定稿
- **PR**：改完交給組員的「請審閱」單，列出改了哪幾行
- **Approve**：組員看過同意
- **Merge**：修改正式進入定稿

## 流程
1. 組長建一個小組 repo，再把組員加成 **collaborator**（有權限 push 的人）。
2. 每個人開**自己的分支**，在上面 add、commit、push。
3. 做好之後發 **PR（Pull Request）**，意思是「請大家看過再合併」。
4. 組員審查、留言，沒問題就按 Approve。
5. **Merge** 合併進 main，讓 main 一直保持是能用的版本。

在整體的位置：寫筆記 → commit → **push 分支 → 發 PR → Actions 試建（CI）→ 審閱 → Merge** → Actions 發佈（CD）→ Pages 上線。

## 指令
```
git switch -c notes/主題        # 開分支
git add . ; git commit -m "notes: ..."
git push -u origin notes/主題   # 推分支
# 到 GitHub 按 Compare & pull request
```

## 我實際做的
- `git switch -c notes/collab-branch-pr`：開一個新分支，並切換過去。
- 在分支上 commit 之後，新版本 `6050088` 只出現在分支上，main 還停在 `1cb8da2`，原本的定稿沒有被動到。
- 把分支 push 上去、發 PR，Actions 試建通過後合併進 main。

## 重點
- 我已經會的 add、commit、push，就是每個組員每天在做的事。
- 分支讓大家同時改又不會打架，PR 讓每次合併都有人審查、也留下紀錄。

<!-- 24in -->
