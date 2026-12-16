---
author: 24in
title: 2 觀念：Git 的四個區域（add、commit、push）
date: 2026-12-16
tags: [git, 課程筆記, 教學]
---
![[L01-git-四個區域.png]]

| 課程步驟 | 指令 | 檔案從哪裡到哪裡 | 為什麼要這一步 |
|---|---|---|---|
| 設定本地資料夾變成 git 專用資料夾 | `git init` | 建立 ③ 本地倉庫（.git 資料夾） | 讓 Git 開始幫這個資料夾記版本 |
| 指定要上傳的檔案 | `git add 檔名` | ① 工作區 → ② 暫存區 | 挑出這次要存的檔案，沒挑的不會被存 |
| 這次上傳到此為止 | `git commit -m "說明"` | ② 暫存區 → ③ 本地倉庫 | 封箱成一個版本，之後可以回到這個版本 |
| 上傳到 Repository | `git push` | ③ 本地倉庫 → ④ 遠端（GitHub） | 備份到網路、讓別人或其他電腦拿得到 |
| 去 GitHub 網頁看 | （瀏覽器） | 檢查 ④ | 確認真的傳上去了 |

- 只有 commit 會產生「版本」，add 只是挑選。
- commit 完還沒 push，GitHub 上看不到，因為版本只在你的電腦。
- 用 `git status` 可以隨時看檔案在哪一區：紅色＝在工作區有改動、綠色＝已在暫存區。

## 學習過程：當時的疑問 → 怎麼想通

**疑問 1：add 跟 commit 不都是「存」嗎？為什麼要分兩步？**
我一開始的筆記寫「add 將資料放到暫存區、commit 覺得資料就緒了，封裝起來」，但還是分不清差在哪。
想通：add 只是「挑」，commit 才是「封箱成一個版本」。分兩步，才能從一堆改動裡只挑一部分存成一筆，做到一件事一筆紀錄。

**疑問 2：.gitignore 寫了，git status 就一定看不到那些檔案嗎？**
我當時寫的是「理論上不會有 ignore 裡面的東西」，不太確定。
想通：.gitignore 只擋「還沒被記錄過」的檔案；已經 commit 過的檔案照樣會被追蹤，歷史裡也刪不掉。所以要在第一次 commit 前就寫好，再用 git status 確認。

**疑問 3：GitHub 網頁上明明改過了，為什麼 git status 還說 up to date？**
在 GitHub 網頁改了首頁之後，回到電腦打 git status，它卻說跟 origin/main 一致。
想通：git status 比的是「電腦記得的雲端狀態」，那是舊消息。git fetch 先去問一次雲端，status 才會說落後 1 筆；確認後再 git pull 把改動拿回來。

![[L01-fetch-前後的-status.png]]

## 相關筆記
- 實際操作：[[notes/devops/01-Git基礎/安裝Git與上傳到GitHub|安裝 Git 與上傳到 GitHub]]
- push 之後發生什麼：[[notes/devops/00-構想流程/L02-全景地圖|全景地圖，一篇筆記怎麼變成網頁]]
- 多人一起改的時候：[[notes/devops/03-團隊協作/分支與PR|分支與 PR]]

<!-- 24in -->
