# FF6 T-Edition 3.0.7 繁體中文補丁

![女神戰](images/battle-goddess.png)

超任《Final Fantasy VI》改版 T-Edition 3.0.7 的繁體中文補丁（不是 IC 版）。目前版本 **FIX27**。

## 下載

**[下載 FF6T_FIX27.zip](../../raw/HEAD/FF6T_FIX27.zip)**（2.6 MB，裡面是 IPS 補丁）

這裡不提供 ROM，請自己準備日文版。

## 怎麼用

1. 準備日文版《Final Fantasy VI》1.0 的 ROM，要用**沒有檔頭**的（無檔頭，No Header），先備份一份。
2. 把下載的 ZIP 解壓縮，用 Lunar IPS 之類的工具，把裡面的 IPS 打在日文版上。已經包含 T-Edition，不用另外先打。
3. 用 Snes9x 1.62 開啟打好的檔案。

不會用工具的話，這個專案的 GitHub Pages 網頁可以直接選檔案打補丁，檔案不會上傳。

### 怎麼看有沒有檔頭

在 ROM 檔案上按右鍵，選「內容」，看「大小」後面括號裡的位元組：

| 位元組 | 說明 |
| --- | --- |
| 3,145,728 | **沒有檔頭**，可以直接用 |
| 3,146,240 | **有檔頭**，多了 512 位元組，要先移除檔頭才能打 IPS，不然遊戲會壞掉 |

網頁版的打補丁功能兩種都可以用，會自動處理檔頭。

### 核對檔案

| 檔案 | 大小 | CRC32 |
| --- | --- | --- |
| 日文版 1.0（無檔頭） | 3,145,728 位元組 | `45EF5AC8` |
| 打好之後 | 8,388,608 位元組 | `3441684F` |

IPS 不會檢查 ROM 對不對，打錯版本遊戲會壞掉。

## 遊戲畫面

| ![城鎮對話](images/town-talk.png) | ![主選單](images/menu.png) | ![崩壞後的世界地圖](images/airship.png) |
| :---: | :---: | :---: |
| 城鎮對話 | 主選單 | 崩壞後的世界地圖 |

| ![復活雷歐](images/battle-leo.png) | ![機械清單](images/battle-tools.png) | ![魔法清單](images/battle-magic.png) |
| :---: | :---: | :---: |
| 復活雷歐 | 機械清單 | 魔法清單 |

| ![道具清單](images/items.png) | ![裝備畫面](images/equip.png) | ![更衣室](images/dressing-room.png) |
| :---: | :---: | :---: |
| 道具清單 | 裝備畫面 | 更衣室 |

| ![競技場](images/colosseum.png) | ![鬼神戰](images/battle-fiend.png) | ![熔岩洞窟](images/lava.png) |
| :---: | :---: | :---: |
| 競技場 | 鬼神戰 | 熔岩洞窟 |

| ![納爾謝](images/narshe-talk.png) | ![魔神戰](images/battle-demon.png) | ![凱夫卡之塔，三隊會合](images/tower.png) |
| :---: | :---: | :---: |
| 納爾謝 | 魔神戰 | 凱夫卡之塔，三隊會合 |

截圖來自測試用的進度，所以等級和道具都是滿的。補丁不會給你這些。

## 修了什麼

- 巴南木筏、蛇之溝渠、礦車一直繞圈出不去
- 戰鬥中隨機黑畫面當機
- 補翻 T-Edition 新增的劇情、任務和地名
- 放大道具清單、戰鬥清單和怪物名稱的字
- 競技場對戰、幻獸、特技、設定畫面的破圖
- 「%」顯示成「耗」、部分道具名稱變成亂字

怪物能力和遊戲難度沒有更動。

## 測試狀況

由程式操作 Snes9x 1.62 核心，從新遊戲玩到結局，並測過競技場 255 種下注道具和編號 0 到 719 的戰鬥，沒有出現當機。測試時使用了全裝備、補血等輔助。

還沒確認的：

- 其他模擬器和實機
- 部分支線只在較早的版本測過，例如魂之祠堂、幻獸界、水晶之塔
- 歌詞、墓碑謎題和少數名字刻意保留原文

從舊版換過來時，請從遊戲裡的存檔點讀檔，不要用舊版的即時存檔。

## 製作

- T-Edition 原作者：Tsushiy
- 英文版 3.0.7：Mato（Clyde Mandelin）翻譯，New Game Plus 團隊維護更新（Kain Stryder、Lazarus_DS、dn、Serity），[英文版發布頁](https://ngplus.net/mods/final-fantasy-vi-t-edition/releases/3-0-7/)
- 繁體中文版：Bruce-rabbit，以上面的英文版 3.0.7 為底製作
- 遊戲字型與網頁標題字型：Cubic 11 俐方體（SIL OFL 1.1）

這是玩家自製的非官方免費補丁，與 Square Enix 無關。
