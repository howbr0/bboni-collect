# Bboni 收案錄製頁

手機或筆電用 Chrome 開 GitHub Pages 網址就能用：相機錄影＋Bboni 手環原始 IMU（藍牙 1600/1603）用同一個時鐘記錄，加上收案段落標記。

- 需要支援 Web Bluetooth 的 Chrome／Edge（Android、Windows、macOS）。**iPhone**：Safari／Chrome 不支援網頁藍牙，請到 App Store 下載「Bluefy」，用 Bluefy 開這個網址（錄完用「分享／儲存」→「儲存到檔案」）。
- 所有資料只存在你的裝置（瀏覽器暫存＋下載的檔案），不會上傳到任何伺服器。
- 錄完的 4 個檔案（`_video`、`_imu.csv`、`_marks.csv`、`_meta.json`）拿到電腦用 `autolabel.py` 自動標註。

這個 repo 只放錄製頁本身（`index.html`）；更新方式：把 `collect_app/recorder.html` 複製成 `index.html` 再推上來。
