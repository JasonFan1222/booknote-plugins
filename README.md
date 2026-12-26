# 「本土社會心理專業資源」的 AI 助手外掛

讓網站的編輯作者把 Claude、Codex、Antigravity 接到「本土社會心理專業資源」，讀自己能修改的文章，並以**草稿**提出修改。

- **只有編輯作者與網站管理者能用。** 其他帳號的 AI 連不進來。
- AI 只讀得到你能修改的文章（你自己寫的、被授權共同編輯的；專區管理者是整個專區的，網站管理者是全部）。你只能閱讀的文章、修訂與審核紀錄、你的私人筆記與釘選，它都讀不到。
- AI **不能直接改任何內容**。它送出的是草稿，要有人在網站上看過差異、按「採用」。已發布的文章，編輯作者採用後會成為一份修訂，送審通過才會更新；網站管理者採用後會馬上更新。新文章採用後是還沒發布的草稿，編輯作者要送審，網站管理者可以直接發布。
- 草稿可以有**文字顏色、底色、底線**，也可以附**你電腦裡的圖片**（PNG、JPEG、WebP、GIF，一張最多 4 MB）。草稿被採用之前，修改既有文章的圖片，只有能修改那篇文章的人看得到；新文章的圖片，只有送出的人、那個專區的專區管理者和網站管理者看得到。
- 文章每次被改動，舊的內容都會留在版本紀錄，可以還原。

所有程式連的是同一個位址：

```
https://socialpsyproknowshare.org/api/mcp
```

第一次連線時，程式會開瀏覽器請你登入網站並按「同意連線」。網站的「設定 › 連接 AI 助手」有同樣的說明，也可以在那裡撤銷已經同意過的程式。

每一種程式都有兩種做法：**只加連線**（最簡單，一定可行），或**安裝外掛**（連線之外多一份使用說明，教 AI 怎麼讀文章、怎麼提草稿）。

## Claude（網頁版、桌面版）

打開「Connectors（連接器）」設定 → **Add custom connector** → 貼上上面的位址 → 照畫面登入並同意。

## Claude Code

只加連線：

```bash
claude mcp add --transport http socialpsyproknowshare https://socialpsyproknowshare.org/api/mcp
```

然後在 Claude Code 裡輸入 `/mcp`，選 socialpsyproknowshare 登入。

安裝外掛（這個儲存庫本身就是一個外掛市集）：

```bash
claude plugin marketplace add JasonFan1222/socialpsyproknowshare-plugins
claude plugin install socialpsyproknowshare@socialpsyproknowshare-plugins
```

裝好後同樣用 `/mcp` 登入。使用說明的技能叫 `/socialpsyproknowshare:coedit`，Claude 也會在你提到這個網站的文章時自己套用。

## Codex

只加連線：

```bash
codex mcp add socialpsyproknowshare --url https://socialpsyproknowshare.org/api/mcp
codex mcp login socialpsyproknowshare
```

（或把 `codex/config.toml` 的內容加進 `~/.codex/config.toml`，再執行第二行登入。）

加上使用說明，把技能複製到 Codex 找得到的位置：

```bash
git clone https://github.com/JasonFan1222/socialpsyproknowshare-plugins.git
mkdir -p ~/.agents/skills
cp -R socialpsyproknowshare-plugins/skills/socialpsyproknowshare-coedit ~/.agents/skills/
```

外掛包在 `codex/socialpsyproknowshare/`，市集檔在 `.agents/plugins/marketplace.json`：

```bash
codex plugin marketplace add JasonFan1222/socialpsyproknowshare-plugins
```

再到 Plugins Directory 安裝 socialpsyproknowshare。

## Antigravity

只加連線：**Plugins › Installed › MCP Servers › Add MCP Server（＋）› Custom**，在 Server URL 貼上上面的位址，按 Continue、Add，再按 **Authenticate**。瀏覽器登入並同意後會顯示一組授權碼，貼回 Antigravity 按 Submit。

用命令列的話：

```bash
agy mcp add --type http socialpsyproknowshare https://socialpsyproknowshare.org/api/mcp
```

或把 `antigravity/mcp_config.json` 的內容併入 `~/.gemini/config/mcp_config.json`。

加上使用說明（和 Codex 用同一份技能，放在同一個位置）：

```bash
git clone https://github.com/JasonFan1222/socialpsyproknowshare-plugins.git
mkdir -p ~/.agents/skills
cp -R socialpsyproknowshare-plugins/skills/socialpsyproknowshare-coedit ~/.agents/skills/
```

外掛包在 `antigravity/socialpsyproknowshare/`：

```bash
git clone https://github.com/JasonFan1222/socialpsyproknowshare-plugins.git
agy plugin install ./socialpsyproknowshare-plugins/antigravity/socialpsyproknowshare
```

## 上傳圖片的條件

AI 要能在你的電腦上執行指令，才能把圖片檔傳上去：Claude Code、Codex、Antigravity 可以；Claude 網頁版不一定可以。傳不了的時候，文字草稿照樣能送，圖片在採用後自己到編輯畫面放。

## 已經裝過的人怎麼更新

- Claude Code：`claude plugin marketplace update socialpsyproknowshare-plugins`，再執行 `claude plugin update socialpsyproknowshare@socialpsyproknowshare-plugins`。
- Codex、Antigravity：在 `socialpsyproknowshare-plugins` 資料夾執行 `git pull`，再把 `skills/socialpsyproknowshare-coedit` 重新複製一次。

只加連線的，如果看不到 `attach_images` 這個工具，把程式關掉重開。

### 1.2.0 之前裝的（那時候叫 booknote）

外掛改了名字，網站也換了網址，所以要先移除舊的，再照上面的步驟重新加一次，並重新登入：

```bash
claude plugin uninstall booknote@booknote-plugins
claude plugin marketplace remove booknote-plugins
```

只加連線的：

```bash
claude mcp remove booknote
codex mcp remove booknote
```

Antigravity 到 **Plugins › Installed › MCP Servers** 刪掉 booknote。複製過使用說明的，刪掉 `~/.agents/skills/booknote-coedit` 這個資料夾。

## 這個儲存庫裡有什麼

| 路徑 | 給誰用 |
| --- | --- |
| `.claude-plugin/marketplace.json`、`claude/socialpsyproknowshare/` | Claude Code 的市集與外掛 |
| `.agents/plugins/marketplace.json`、`codex/socialpsyproknowshare/`、`codex/config.toml` | Codex 的市集、外掛與設定片段 |
| `antigravity/socialpsyproknowshare/`、`antigravity/mcp_config.json` | Antigravity 的外掛與設定片段 |
| `skills/socialpsyproknowshare-coedit/` | 單獨的使用說明（Codex 與 Antigravity 都讀 `~/.agents/skills`） |

這裡只有「怎麼連」與「怎麼用」的說明，沒有任何帳號、金鑰或文章內容。

## 驗證狀態

- Claude Code 的外掛與市集：通過 `claude plugin validate`。
- Codex 與 Antigravity 的外掛包：依各自的官方文件撰寫。如果安裝外掛遇到問題，請改用上面「只加連線」的做法，那是各家文件記載的標準方式。
