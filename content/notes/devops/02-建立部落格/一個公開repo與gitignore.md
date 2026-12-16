---
title: 2 觀念：一個公開 repo，誰看得到什麼
author: 24in
date: 2026-12-16
tags: [github, gitignore, 課程筆記, 教學]
---
> 一句話：一個公開 repo 放網站程式和筆記，不想公開的東西寫進 `.gitignore`，只留在自己電腦。

## 三樣東西，給誰看
| 東西 | 比喻 | 誰看得到 | 放什麼 |
|---|---|---|---|
| 自己電腦的 `raw/`、`wiki/` | 日記本 | 只有自己 | 原始素材、草稿、學習過程 |
| 公開 repo study-blog | 作品集的後台 | 任何人，廠商會看 | Quartz 網站程式、`content/` 筆記、流程檔、commit 紀錄 |
| Blog 網站 | 作品集的展示櫃 | 任何人 | Actions 從 repo 自動做出來的網頁 |

## .gitignore 是什麼
- 一張「Git 請當作沒看到」的清單。列在上面的資料夾不會被 add，也就不會被 commit、push。
- 免費版 GitHub Pages 要求 repo 公開，所以保密靠的是這張清單，不是另開一個私人 repo。
- **只擋以後，擋不了以前**：已經 commit 過的檔案，就算之後寫進清單，歷史紀錄裡還是看得到。所以要在第一次 commit 前就寫好。
- 用 `git status --ignored` 檢查：前面標 `!!` 的就是被擋住的。

## 為什麼網站程式也放在 repo 裡
- clone 下來就能用 `npx quartz build --serve` 在自己電腦先預覽，確認沒問題再 push。
- 本機和 Actions 跑的是同一支程式，本機看到什麼，上線就是什麼。
- 組員拿到的是同一份結構，跟講義對得上。

## 重點
- 公開 repo 和 Blog 是同一份內容的兩面：repo 是原料，Blog 是自動做出來的成品。
- 公開前要檢查：不能有 Email、電腦使用者名稱、密碼或金鑰。

過程理解錯誤：[[notes/devops/過程錯誤/私人與公開repo|以為保密要另開私人 repo]]

## 相關筆記
- 實際怎麼做：[[notes/devops/02-建立部落格/2026-12-16-搬到講義的單一repo結構|1 實作：把部落格搬到講義的一個 repo 結構]]
- add、commit 在哪一層：[[notes/devops/01-Git基礎/L01-git-四個區域|Git 的四個區域]]

<!-- 24in -->
