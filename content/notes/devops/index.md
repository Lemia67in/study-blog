---
title: DevOps
author: 24in
date: 2026-12-14
tags: [devops, 學習歷程]
---
我想學 DevOps，所以選擇**邊做邊學**：自己做一個技術部落格。用 Obsidian 寫筆記，用 Quartz 把筆記轉成網站，再透過 GitHub Actions 自動發佈到 GitHub Pages。這段過程會用到版本控制、雲端倉庫、自動化建置與部署，剛好就是 DevOps 的核心。

## 學習地圖（照順序讀）
| 階段 | 內容 | 進度 |
|---|---|---|
| [[notes/devops/00-構想流程/index\|00 構想流程]] | 整體要做什麼、筆記怎麼變成網頁 | 完成 |
| [[notes/devops/01-Git基礎/index\|01 第一階段：Git 基礎]] | 安裝 Git、登入 GitHub；add、commit、push | 完成 |
| [[notes/devops/02-建立部落格/index\|02 第二階段：建立部落格上線]] | 公開 repo、Actions、Pages；私人與公開 | 完成，網站已上線 |
| [[notes/devops/03-團隊協作/index\|03 第三階段：團隊協作]] | 分支、PR、合併 | 練習中 |

## 成果
- 部落格：https://lemia67in.github.io/devops-wiki/
- 公開 repo：https://github.com/Lemia67in/devops-wiki

## 我學到的事
- add 是挑選，commit 是存版本，push 是上傳。
- 先看全貌再動手，才知道每一步在整體裡的位置。
- 倉庫只放自己寫的東西，工具交給自動化去下載。
- 公開前一定要檢查有沒有個資、密碼或金鑰。
- 協作靠分支和 PR，main 永遠保持是能用的版本。

## 接下來
- 練完 PR 的審查與合併。
- 補上更多概念：commit 與 hash、HEAD 與 origin/main、Actions 的運作方式。

<!-- 24in -->
