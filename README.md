# PDF 依檔案大小拆分工具

可部署到 GitHub Pages 的純前端 PDF 拆分工具。使用者選擇 PDF、設定每個輸出檔案的大小上限，程式依頁面順序建立多個 PDF，最後打包成 ZIP 下載。

## 功能
- 以 MB 設定每個輸出 PDF 的大小上限
- 按原始頁面順序自動分組
- 顯示各輸出檔案大小與頁碼範圍
- 多個 PDF 打包成 ZIP 下載
- PDF 檔案只在使用者瀏覽器內處理，不會上傳到網站伺服器
- 支援拖放檔案

## 部署到 GitHub Pages
1. 在 GitHub 建立一個新的 Repository。
2. 將 `index.html` 上傳到 Repository 根目錄。
3. 進入 **Settings → Pages**。
4. 在 **Build and deployment** 選擇 **Deploy from a branch**。
5. Branch 選 `main`，資料夾選 `/ (root)`，按 Save。
6. 等待 GitHub Pages 部署完成，使用顯示的網址開啟工具。

## 使用方式
1. 開啟 GitHub Pages 網址。
2. 選擇或拖曳 PDF。
3. 輸入每個 PDF 的最大大小（MB）。
4. 按「開始拆分 PDF」。
5. 按「下載全部檔案（ZIP）」。

## 注意事項
- 本工具使用整頁作為拆分單位，不會切開單一頁面的內容。
- 若某一頁本身就大於設定上限，該頁會獨立輸出，並標示超過上限。
- PDF 的重建可能改變檔案內部結構，因此輸出大小不一定等於原 PDF 中對應頁面的原始資料大小。
- PDF-lib 與 JSZip 透過 CDN 載入；第一次開啟及使用時需要網路連線。
- 加密或密碼保護的 PDF 可能無法處理，請先解除保護。
- 大型 PDF 會使用較多瀏覽器記憶體，建議使用最新版 Chrome、Edge 或 Safari。

## 技術
- HTML / CSS / JavaScript
- [pdf-lib](https://pdf-lib.js.org/)
- [JSZip](https://stuk.github.io/jszip/)
