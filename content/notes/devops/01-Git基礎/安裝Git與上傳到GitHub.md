---
title: 1 實作：安裝 Git、登入 GitHub、上傳到 GitHub
author: 24in
date: 2026-12-14
tags: [git, github, 課程筆記, 作業]
---
# 第二步：把專案上傳到 GitHub（實作紀錄）

課程步驟：
1. 安裝 git 命令列
2. 本地登入 GitHub 帳號
3. 設定本地資料夾變成 git 專用資料夾 → `git init`
4. 指定要上傳的檔案 → `git add 檔名`
5. 這次上傳到此為止（停止這次要追加的檔案，封裝，註解）→ `git commit -m 註解`
6. 把那個檔案 commit 上傳到 Repository（推到遠端 repo）→ `git push`
7. 去網頁的 GitHub 看一下是否真有檔案（回到 GitHub 網頁做檢查）

步驟 3～6 背後的觀念：[[notes/devops/01-Git基礎/L01-git-四個區域|Git 的四個區域]]。

> 這次拆成兩個 repo：`devops-notes`（私人，放筆記，就是 `過程/`）和 `devops-wiki`（公開，放網站，就是 `過程/工作區/`）。
> 原因：免費版 GitHub Pages 要求 repo 公開，公開 repo 的每個檔案別人都看得到。
> 後來發現拆兩個 repo 是理解錯誤。過程理解錯誤：[[notes/devops/過程錯誤/私人與公開repo|以為保密要另開私人 repo]]；正確的觀念：[[notes/devops/02-建立部落格/一個公開repo與gitignore|2 觀念：一個公開 repo，誰看得到什麼]]

---

## 步驟 1：確認 Git 已安裝
![[git-step1-version.png]]

- `git --version`：顯示版本，有版本號就代表裝好了。
- `where git`：顯示 git 程式放在哪裡。

## 步驟 2-1：建立 GitHub 帳號
- 在 https://github.com/signup 註冊，帳號 `Lemia67in`。
- 密碼、機器人驗證、Email 驗證碼都要自己完成。

## 步驟 2-2：告訴 Git 你是誰
![[git-step2a-config.png]]

- `user.name`、`user.email`：每次 commit 都會記下來，像簽名。
- `--global`：這台電腦所有專案都用這個設定。
- `init.defaultBranch main`：新專案主分支叫 main，跟 GitHub 一樣。
- `core.quotepath false`：中文檔名正常顯示，不會變亂碼。
- 設定成功時 Git 不會顯示訊息；用 `git config --global --list` 檢查。
- 同一個設定再設一次，新的值會蓋掉舊的（名字從 Lemia 改成 Lemia67in 就是這樣）。

## 步驟 2-3：本地登入 GitHub
![[git-step2b-login.png]]

- Git Credential Manager（Git 內建的登入小幫手）會開瀏覽器讓你登入並按 Authorize。
- 登入後憑證存在 Windows「認證管理員」，之後 push 不用再輸密碼。
- `git credential-manager github list` 列出已登入的帳號。

## 步驟 3：git init
![[git-step3-init.png]]

- `git init`：在資料夾裡建立隱藏的 `.git` 資料夾，所有版本紀錄都存在這裡。
- `git status`：查看目前狀態。
  - `On branch main`：在 main 分支。
  - `No commits yet`：還沒有任何版本。
  - `Untracked files`：Git 看得到、但還沒管理的檔案。
- `.gitignore` 裡寫了 `工作區/`，所以網站資料夾不會出現在這個 repo。

## 步驟 4：git add
![[git-step4-add.png]]

- `git add .`：把目前資料夾全部檔案放進「暫存區」（像寄包裹前先放進箱子）。`.` = 全部。
- 也可以一個一個加：`git add AGENTS.md`。
- `LF will be replaced by CRLF` 不是錯誤：Windows 和 Linux/Mac 的換行寫法不同，Git 自動轉換，內容不變。
- 加完後 `git status` 顯示 `Changes to be committed`：已裝箱、等封箱。

## 步驟 5：git commit -m 註解
![[git-step5-commit.png]]

- `git commit -m "notes: 第一次上傳筆記"`：把暫存區封箱成一個版本，附上說明。
- `e298d09`：版本編號（hash）的前 7 碼，以後用它指定這個版本。
- `root-commit`：整個 repo 的第一個版本。
- `10 files changed, 328 insertions(+)`：存了 10 個檔案，新增 328 行（PDF 不算行數）。
- `git log --oneline`：一行一個版本的歷史，最新在最上面。
- `working tree clean`：所有修改都已存進版本。

## 步驟 6：git push
![[git-step6-push.png]]

- 上傳前先確認 GitHub 上的 repo 是 **Private**（第一次建立時把「Private」填成了名字，repo 變成公開，改名並改成私人後才上傳）。
- `git remote add origin <網址>`：告訴 Git 雲端倉庫的地址，`origin` 是這個地址的暱稱。
- `git remote -v`：確認地址，fetch（下載）和 push（上傳）各一行。
- `git push -u origin main`：把本地 main 的 commit 送上 GitHub。`-u` 會記住「本地 main ↔ origin/main」這組配對，以後只要打 `git push` 就好。
  - `* [new branch] main -> main`：GitHub 上原本沒有 main，這次新建了。
- `git status` 出現 `Your branch is up to date with 'origin/main'`：本地和雲端一致。
- 還沒 add 的 7 個檔案（步驟截圖與這份筆記）不會被上傳，只有 commit 過的才會。

## 步驟 7：回到 GitHub 網頁做檢查
![[git-step7-github.png]]
- 網址：https://github.com/Lemia67in/devops-notes
- repo 名稱旁邊有 **Private** 標籤：只有自己看得到。
- `1 Commit`，編號 `e298d09`，訊息「notes: 第一次上傳筆記」：和本地的 `git log` 一致。
- 檔案都在：.obsidian、筆記圖片、筆記文檔、.gitignore、AGENTS.md、CLAUDE.md、操作手冊與交接.md。
- 作者顯示「Lemia67in and claude」，因為 commit 訊息裡有 Co-Authored-By 這一行。
- 這張圖之後新增的步驟圖和這份筆記還沒 commit，所以網頁上還看不到，要再做一次 add → commit → push。

## 練習：第二次 add → commit → push
![[git-step8-second.png]]
- `git add 筆記文檔 筆記圖片 操作手冊與交接.md`：這次不用 `.`，只挑要的資料夾和檔案放進暫存區。
- `git status --short`：`A` = 新加入（Added），`M` = 修改過（Modified）。
- `git commit -m "..."`：封裝成第二個版本 `c35e9d2`。
- `git push`：不用再加 `-u origin main`，因為第一次 push 已經記住「本地 main ↔ origin/main」的配對。
  - `e298d09..c35e9d2 main -> main`：雲端的 main 從舊版本更新到新版本。
- `git log --oneline`：現在有兩筆，新的在上面。
- `working tree clean`：全部都存好、也上傳了。

<!-- 24in -->
