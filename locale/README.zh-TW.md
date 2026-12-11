<p align="center">
  <a href="https://picorca.com/">
    <img src="https://github.com/user-attachments/assets/7bcf4baa-e2eb-4854-87c4-680b5eb02137" alt="Picorca" width="400" />
  </a>
</p>

<p align="center">
  <a href="../README.md" lang="en">English</a> ·
  <a href="README.zh.md" lang="zh">简体中文</a> ·
  <strong><a href="README.zh-TW.md" lang="zh-TW">繁體中文</a></strong> ·
  <a href="README.fr.md" lang="fr">Français</a> ·
  <a href="README.ja.md" lang="ja">日本語</a> ·
  <a href="README.de.md" lang="de">Deutsch</a>
</p>

<p align="center">
  <strong>保護隱私的點對點工作空間，專為影像素材管理與創意協作而設計。</strong>
</p>

<p align="center">
  <a href="https://picorca.com/">官方網站</a> ·
  <a href="https://github.com/POrcaTeam/Picorca/releases">下載</a> ·
  <a href="https://github.com/POrcaTeam/Picorca/discussions">社群</a> ·
  <a href="https://picorca.com/feedback-form">意見回饋</a>
</p>

---

## 概覽

Picorca 是一款用於整理、分享影像素材並進行協作的桌面應用程式，無須將集中式雲端服務作為專案資料的權威來源。專案保存在你的裝置上；當你選擇協作時，Picorca 透過點對點網路連接獲得授權的參與者，同步共享專案中的內容。

它適合設計師、創意團隊及 AI 輔助工作流程，讓影像素材庫既方便瀏覽，又始終由團隊掌控。建立專案、匯入素材、以資料夾和標籤整理內容，再將專案分享給需要存取的人。

Picorca 由 POrca Team 開發。感謝 [Iroh](https://github.com/n0-computer/iroh) 團隊，他們的網路技術協助我們實現點對點協作的願景。

## 為什麼選擇 Picorca

| | 帶來的價值 |
| --- | --- |
| **本機優先，掌握資料** | 專案與素材保存在本機，由你決定作品的儲存位置。 |
| **點對點協作** | 直接與獲得授權的協作者分享專案，無須將素材庫移至集中式儲存庫。 |
| **專為視覺創作設計** | 在一個桌面工作空間中瀏覽、搜尋、標記、預覽、編輯和匯出影像素材。 |
| **支援 AI 工作流程** | AI 用戶端可透過本機 MCP 伺服器操作目前的專案。 |

## 功能

### 整理持續成長的素材庫

- 匯入影像素材，並保留清楚的資料夾結構。
- 透過資料夾、標籤、中繼資料、預覽和搜尋，快速找到所需素材。
- 在應用程式中檢視影像資訊與 AI 相關中繼資料。
- 需要在其他地方使用時，將選取的素材匯出至磁碟。

### 協作時依然掌握控制權

- 依工作流程建立個人專案或共享專案。
- 透過分享憑證邀請協作者，即時同步專案內容。
- 支援節點間直接連線，複雜網路環境下可透過中繼服務協助連線。
- 妥善保管存取憑證：持有分享憑證的人可能可以加入對應專案。

### 串接你的創意工具鏈

- 在專用的桌面環境中編輯和管理素材。
- 使用內建的多語言翻譯功能處理文字與影像內容。
- 透過影像語意搜尋探索視覺相似的素材。
- 設定素材輸出和壓縮偏好，更有效地管理本機儲存空間。

## 透過 MCP 支援 AI 輔助素材工作流程

Picorca 內建 [模型上下文協定（MCP）](https://modelcontextprotocol.io/) 伺服器，讓 Codex 等本機 AI 用戶端能夠操作 Picorca 目前開啟的專案。如此一來，產生的素材便能與其他作品一起存入有條理的素材庫，無須散落在下載目錄和暫存資料夾中。

啟用 MCP 後，AI 用戶端可以：

- 檢視目前的專案、資料夾、標籤、支援的素材類型和素材中繼資料。
- 搜尋影像素材，包括在支援的情況下進行向量相似度搜尋。
- 將單一或多個產生的素材匯入目前的專案。
- 建立資料夾、新增標籤和移動素材，維持素材庫的整齊。
- 讀取素材預覽和中繼資料，用於後續創意工作流程。

### 連接 MCP 用戶端

1. 在 Picorca 中開啟專案。
2. 前往 **設定 → MCP 服務**（Settings → MCP Service），開啟 **啟用 MCP**（Enable MCP）。
3. 將產生的 **MCP 設定**（MCP Config）複製到 MCP 用戶端的設定中。
4. 用戶端使用專案期間，請保持 Picorca 執行。

Picorca 的 MCP 服務僅在本機 `127.0.0.1` 上提供，並要求使用產生的 Bearer 權杖。請像保護密碼一樣保護該權杖；如果發生外洩，請在設定中更新。你也可以啟用 **唯讀模式**（Read-only Mode），允許用戶端檢視素材，同時禁止匯入、標記和移動操作。

Picorca 顯示的設定結構如下；請使用應用程式實際提供的 URL 和權杖：

```json
{
  "mcpServers": {
    "picorca": {
      "url": "http://127.0.0.1:<port>/mcp",
      "headers": {
        "Authorization": "Bearer <your-token>"
      }
    }
  }
}
```

## 快速入門

1. 從 [GitHub Releases](https://github.com/POrcaTeam/Picorca/releases) 下載並安裝最新版本。
2. 啟動 Picorca，建立新專案或開啟現有專案。
3. 將檔案或資料夾拖入專案以匯入素材。
4. 使用資料夾和標籤整理素材，準備協作時再分享專案。

產品更新與使用指南請造訪 [picorca.com](https://picorca.com/)。

## 平台支援

| 平台 | 狀態 |
| --- | --- |
| **macOS 13（Ventura）或更新版本** | 現已支援 Intel（x86_64）和 Apple Silicon（ARM64）Mac。 |
| **Windows** | 計畫在未來版本中支援。 |
| **Linux** | 目前不支援。 |

Windows 版本的相關資訊將透過 [GitHub Releases](https://github.com/POrcaTeam/Picorca/releases) 和 [Picorca 官方網站](https://picorca.com/) 發布，目前尚未公布發布日期。

## 社群與意見回饋

- 需要協助或想分享想法？歡迎在 [GitHub Discussions](https://github.com/POrcaTeam/Picorca/discussions/new?category=help) 發起討論。
- 發現問題？請提交描述清楚的 Issue，並附上重現步驟。
- 有產品建議？請透過[意見回饋表單](https://picorca.com/feedback-form) 告訴我們。
- 在 [Crowdin](https://crowdin.com/project/picorca) 上協助改善翻譯。

## 發展規劃

我們將持續改善點對點協作、素材整理、AI 輔助工作流程和多語言支援。Windows 支援已列入計畫，具體時間與範圍將在確定後公布。

## 安全說明

Picorca 提供本機優先和點對點功能，共享內容的安全也取決於你的存取權限管理方式。分享憑證和 MCP 權杖可以授予專案資源的存取權限，請僅透過可信任的管道傳送，並在需要時更換 MCP 權杖。
