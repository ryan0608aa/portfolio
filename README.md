# 個人簡歷網站 (Personal Portfolio)

## 版本控制與 git revert 說明
我在這次作業中使用 `git revert` 回復某個 commit（還原背景色改為黃色的測試修改），原因是為了在不破壞既有 Git 歷史紀錄的前提下，安全地撤銷不適合的樣式變更，保留完整的開發與修正軌跡。

## A/B 版本實驗說明 (Skills 區塊)
* **採用版本（B：標籤雲版 `feature/skills-tags`）**：視覺排版簡潔俐落，搭配 hover 縮放互動能清楚呈現多項軟硬實力，且在手機版窄螢幕下的自動換行適應性較佳。
* **未採用版本（A：進度條版 `feature/skills-bars`）**：百分比數值缺乏客觀衡量標準，容易造成視覺資訊過於擁擠，因此保留該 PR 不予合併。# portfolio