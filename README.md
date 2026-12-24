# 時計工坊（Chrono Workshop）

一款結合 **3D 冬夜木屋工坊場景** 與 **齒輪應力解謎** 的嚴肅教學網頁遊戲，單一離線 `index.html` 即可直接遊玩。

## 線上遊玩（GitHub Pages）

1. 將本資料夾內的所有檔案（確保 `index.html` 位於 Repository 根目錄）上傳至 GitHub Repository。
2. 進入 Repository 的 **Settings → Pages**。
3. **Source** 選擇 **Deploy from a branch**，分支選 **`main`**、資料夾選 **`/ (root)`**，按下 **Save**。
4. 等待約 1–2 分鐘後，即可直接開啟：
   `https://<你的GitHub帳號>.github.io/<Repository名稱>/`

> 提示：若使用 GitHub 的 `blob/main/index.html` 連結只會顯示原始碼；必須開啟 **GitHub Pages** 網址（`github.io`）才能直接遊玩。

## 內容說明

- `index.html`：已內嵌 Three.js、CC0 貼圖、CC0 真實音效與背景音樂、中英文字型子集的完整單檔遊戲（無外部相依資源）。
- `.nojekyll`：停用 Jekyll 建置以加速 GitHub Pages 部署。
- `CREDITS.md`：所有 CC0 素材來源與授權名單。
