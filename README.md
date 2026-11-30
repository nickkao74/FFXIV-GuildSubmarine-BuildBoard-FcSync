# FC Sync — Dalamud 插件發布庫

這裡發布「潛艇工房看板」的 Dalamud 插件 **FC Sync**，並維護給 Dalamud 用的自訂插件庫清單 `repo.json`。

## 安裝

1. 在遊戲內輸入 `/xlsettings`，切到「測試版」（Experimental）分頁。
2. 在「自訂插件倉庫」（Custom Plugin Repositories）新增下列網址，按「＋」後儲存：

   ```
   https://raw.githubusercontent.com/nickkao74/FFXIV-GuildSubmarine-BuildBoard-FcSync/main/repo.json
   ```

3. 輸入 `/xlplugins`，搜尋 **FC Sync** 並安裝。

## 使用

需要先安裝 Allagan Tools。插件只讀取部隊儲物櫃的內容並上傳到你設定的看板網址，不操作遊戲。

- `/fcsync url <看板網址>`：設定看板網址
- `/fcsync token <上傳權杖>`：設定上傳權杖
- `/fcsync`：查看狀態

## 內容

- `repo.json`：Dalamud 插件清單，每個插件一筆。
- 插件 zip 放在本庫的 [Releases](https://github.com/nickkao74/FFXIV-GuildSubmarine-BuildBoard-FcSync/releases)，標籤格式為 `<InternalName>-v<版本>`。
