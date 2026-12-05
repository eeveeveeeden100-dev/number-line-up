# 數字排排隊 · Number Line-Up

一個純前端的網頁小遊戲：畫面上有三張打亂次序的數字卡，玩家要由小到大依序點選，選完後顯示結果。

## 玩法

- 每關發出 **三張** 打亂的數字卡（1–99，互不重複）
- 由小到大點選：點對會翻成綠色並標上「第 1 / 2 / 3 位」
- 點錯會變紅震動，並直接告訴你正確答案是哪一張
- 三張都排對後結算，顯示得分、連勝與正確順序

## 計分

| 情況 | 分數 | 連勝 |
| --- | --- | --- |
| 全部排對 | +10，連勝加成每級 +2（上限 +30） | +1 |
| 點錯 | 0 | 歸零 |

## 操作

- 滑鼠／觸控點擊卡片
- 鍵盤：`1` `2` `3` 選卡，`Enter` 進下一關

## 本機執行

沒有任何相依套件，直接用瀏覽器打開 `index.html` 即可。或用任意靜態伺服器：

```bash
python3 -m http.server 8000
# 然後開 http://localhost:8000
```

## 部署

本倉庫包含 GitHub Pages 工作流程（`.github/workflows/deploy.yml`），推送到 `main` 後會自動發布。
在 GitHub 上到 **Settings → Pages → Build and deployment → Source** 選擇 **GitHub Actions** 即可啟用。

## 技術

單一 HTML 檔案，內嵌 CSS 與原生 JavaScript（無框架、無建置步驟）。支援手機與桌面，並尊重 `prefers-reduced-motion`。
