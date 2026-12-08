# Apple Music 抓取無損音檔（Windows）

> [!TIP]
> **📖 完整圖文架設與操作教學（Notion）**：[點此查看 Apple Music 抓取無損音檔完整教學](https://app.notion.com/p/Apple-Music-42d1f38eb70f80fb9a49fb9ad6d08c60?source=copy_link)

> [!IMPORTANT]
> 本教學方法**僅在擁有有效 Apple Music 訂閱資格**的前提下使用，並僅供技術研究、學習與個人備份用途。

在 Windows 電腦透過 **Docker** 本機運行 **Wrapper V2** 並搭配 **Gamdl 4.0**，實現 Apple Music 無損音檔（ALAC / Hi-Res 最高 192kHz）抓取的完整流程紀錄與設定整理。

---

## ✨ 重點內容

- **一次性本機容器建置**：完整整理 Docker Desktop 安裝、Wrapper V2 映像檔編譯，以及 Windows 常見避坑設定（`8080:80`、`10020:10020`、`--privileged` 與掛載 `./data` 保存憑證）。
- **Apple ID 登入與 2FA 驗證**：提供 PowerShell 專用分段指令，避免長網址截斷，重開機後免重登、免再次 2FA。
- **Gamdl 4.0 設定與日常指令**：附帶 `config.yml` 參數設定與常用指令（單曲／整張專輯、個人資料庫歌單、手動挑選 `alac-hires` 192kHz 無損音質）。
- **故障排解速查**：整理容器重啟、日誌檢視與失敗曲目篩選指令。

---

## ⚠️ 免責聲明與參考來源

- 本專案與文件僅供個人學習、技術研究與合法訂閱下之個人備份使用，請勿用於未經授權之散布、重製或商業用途，相關法律與帳號風險概由使用者自行承擔。
- 相關專案與參考來源：
  - [glomatico/wrapper-v2](https://github.com/glomatico/wrapper-v2/releases)
  - [Windows Docker Desktop 參考資料](https://github.com/SeanChang/xuanyuan_docker_proxy/blob/main/blog/windows-docker-desktop.md)
