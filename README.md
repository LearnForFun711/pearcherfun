# 修辭手法挑戰 (Rhetoric Challenge Game)

這是一個基於 Web 技術的中文修辭手法問答遊戲，旨在幫助使用者以輕鬆有趣的方式學習和鞏固各種修辭知識。

## ✨ 特色 (Features)

*   **多種遊戲模式**：針對不同修辭手法設有專門的練習關卡。
*   **互動式學習**：計分、生命值和倒數計時器增加了遊戲的挑戰性和趣味性。
*   **詳細解說**：每道題目都附有詳盡的解釋，不僅告知對錯，更說明原因，深化學習效果。
*   **賽前教學**：每個關卡開始前都有玩法介紹，幫助玩家鞏固知識點。
*   **答題回顧**：遊戲結束後提供完整的答題記錄，方便玩家複盤和檢討。

## 🎮 遊戲模式 (Game Modes)

本遊戲包含以下五種挑戰模式：

1.  **比擬與比喻**：練習明喻、暗喻、借喻、擬人、擬物。
2.  **設問、反問、疑問**：練習三種不同類型的提問方式。
3.  **排比與對偶**：練習排比句和對偶句的區別。
4.  **襯托與對比**：練習正襯、反襯和對比的應用。
5.  **綜合練習**：包含所有修辭手法的終極挑戰。

## 🚀 如何遊玩 (How to Play)

1.  直接在你的電腦上用瀏覽器打開 `index.html` 檔案。
2.  在主選單選擇一個你感興趣的遊戲模式。
3.  閱讀該模式的玩法介紹，然後點擊「開始挑戰」。
4.  在時間限制內盡快回答問題，爭取高分！

## 💻 技術棧 (Tech Stack)

*   HTML5
*   CSS3
*   JavaScript (ES6)

---

## 🔄 如何將專案同步至 GitHub (How to Sync to GitHub)

這份指南將教你如何將你電腦上的專案檔案上傳並同步到你的 GitHub 帳戶。

### 事前準備

1.  **安裝 Git**：確保你的電腦已經安裝了 [Git](https://git-scm.com/downloads)。
2.  **擁有 GitHub 帳戶**：如果你還沒有，可以去 [GitHub 官網](https://github.com/) 註冊一個。
3.  **在 GitHub 上建立一個新的儲存庫 (Repository)**：
    *   登入 GitHub，點擊右上角的 `+` 號，選擇 `New repository`。
    *   為你的儲存庫取一個名字（例如 `rhetoric-game`）。
    *   **不要**勾選 `Add a README file`、`.gitignore` 或 `license` 的選項，因為我們將從本地上傳。
    *   點擊 `Create repository`。你會看到一個頁面，上面有你的儲存庫 URL，格式通常是 `https://github.com/你的用戶名/你的儲存庫名.git`。請複製這個 URL。

### 同步步驟

打開你電腦的**終端機 (Terminal)** 或 **命令提示字元 (Command Prompt / PowerShell)**，然後按照以下步驟操作：

**第 1 步：進入你的專案資料夾**

使用 `cd` 命令切換到你的專案目錄。

```bash
cd c:\Users\user\Desktop\Nicolas\peercherfun\peercherfun
```

**第 2 步：初始化 Git 儲存庫**

這會在你的專案資料夾中建立一個 `.git` 隱藏資料夾，用來追蹤所有變更。

```bash
git init
```

**第 3 步：將所有檔案加入到 Git 的暫存區**

這個 `.` 代表「所有檔案」。

```bash
git add .
```

**第 4 步：提交你的變更**

這就像是為你目前的專案狀態拍一張快照。`-m` 後面的文字是這次提交的說明。

```bash
git commit -m "Initial commit: 完成修辭遊戲專案"
```

**第 5 步：連接你的本地儲存庫到遠端的 GitHub 儲存庫**

將 `<你的儲存庫URL>` 換成你剛剛在 GitHub 上複製的 URL。

```bash
git remote add origin <你的儲存庫URL>
```
*例如：`git remote add origin https://github.com/your-username/rhetoric-game.git`*

**第 6 步：將你的提交推送到 GitHub**

`-u` 這個參數會讓 Git 記住你的設定，未來你只需要輸入 `git push` 即可。`main` 是你本地分支的名稱。

```bash
git push -u origin main
```

完成！現在刷新你的 GitHub 儲存庫頁面，你就會看到所有的專案檔案都已經成功上傳了。

### 未來如何更新？

當你修改了電腦上的檔案後，只需要重複**第 3、4、6 步**即可將變更同步到 GitHub：

```bash
# 1. 將新的變更加入暫存區
git add .

# 2. 提交變更，並寫下這次更新的內容
git commit -m "更新了題庫和玩法介紹"

# 3. 推送到 GitHub
git push
```