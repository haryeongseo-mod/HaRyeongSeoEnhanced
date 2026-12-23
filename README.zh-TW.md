# 夏靈犀非官方更新模組

![夏靈犀非官方更新模組](site/readme-banner.zh-TW.jpg)

[한국어](README.md) | [简体中文](README.zh-CN.md) | **繁體中文** | [日本語](README.ja.md)

讓夏靈犀的故事更加豐富的模組。
《活俠傳》是 Obb Studio 的遊戲，特此聲明本模組並非官方作品，而是非官方同人模組。

**下載頁面：https://haryeongseo-mod.github.io/HaRyeongSeoEnhanced/?lang=zh-TW**

## 模組內容

- 與夏靈犀相識、加深緣分的約 55 萬字專屬劇情與結緣路線
- 新戰鬥、戰鬥背景與團體戰技能
- 新武學秘笈、道具與專屬技能
- 新角色與新表情等

## 安裝

1. 在[最新版本](https://github.com/haryeongseo-mod/HaRyeongSeoEnhanced/releases/latest)頁面下載 `HRS-Installer.exe`。
2. 關閉《活俠傳》後執行安裝程式。
3. 確認遊戲資料夾後點選「安裝」。安裝程式會自動下載並安裝最新版本。
4. 啟動遊戲。

安裝程式預設顯示韓文。在視窗右上角的「언어 / Language」中選擇「繁體中文」即可切換。

如果安裝程式無法下載，請在同一頁面下載 `HaRyeongSeoEnhanced.zip`，**完整解壓縮後**執行其中的「하령서 모드 설치기.exe」。

如果出現「Windows 已保護您的電腦」，請點選「其他資訊」，再點選「仍要執行」。如果提示無法寫入遊戲資料夾，請在安裝程式上按右鍵，選擇「以系統管理員身分執行」。

## 更新與移除

- 更新：再次執行安裝程式，點選「更新」。v1.3.0 之前的安裝程式仍可使用，但新版安裝程式只下載有變動的檔案，建議重新下載。
- 移除：在安裝程式中點選「移除」。存檔不會被刪除。

## 其他語言

目前韓文以外的語言仍在持續改進中，歡迎社群的各位踴躍參與。

填寫翻譯檔案後，模組文字就會顯示為該語言：

1. 開啟遊戲資料夾中的 `mods\HaRyeongSeoEnhanced\Locale\`，進入對應語言的資料夾：`zh-TW` 繁體中文、`zh-CN` 簡體中文、`ja` 日文、`en` 英文。
2. 在 `Strings.csv` 的 `translation` 欄填寫譯文，`korean` 欄是韓文原文。`LuaText.csv` 裡是人物名字等短文字。
3. 以 UTF-8 格式儲存 CSV，然後啟動遊戲。留空的格子會顯示韓文原文。遊戲執行中修改也會從下一句開始生效。

模組會依遊戲語言自動選擇資料夾，裝有日文或英文補丁時使用 `ja` 或 `en`。如需手動指定，請在 `BepInEx\config\hrs.modlocale.cfg` 中設定 `Language`，例如 `Language = zh-TW`。詳細說明見 [Locale/README.md](Locale/README.md)。

譯文檔案的原件位於本倉庫的 [Locale](Locale) 資料夾。更新模組時 `Locale` 資料夾會被替換，請另行備份譯文。歡迎透過 [Pull Request](https://github.com/haryeongseo-mod/HaRyeongSeoEnhanced/pulls) 提交譯文，我們會收錄到下一個版本。如果不方便提交 PR，也可以在 [Issues](https://github.com/haryeongseo-mod/HaRyeongSeoEnhanced/issues) 上傳 CSV 檔案。

## 注意事項

- 本模組規模較大，與其他模組同時使用可能出現問題。在安裝程式中勾選的其他模組會在安裝時移至資源回收筒。
- 建議開始新遊戲。

## 遊玩提示

1. 第一年六月前往伙房
2. 之後前往後山挑柴
3. 前往崆峒派留學

依這個順序進行，就能體驗夏靈犀路線！

## 關於 AI 的使用

- 本模組在程式碼撰寫及部分圖片、影片製作中借助了 AI。
- 不會用 AI 生成的內容替換原版遊戲的圖片、音樂和台詞。
- 原版的劇情內容全部完整保留在遊戲中，本模組新增與夏靈犀相關的劇情。
- 如製作方提出要求，可能會修改內容或停止發布。

## 遇到問題

請在 [Issues](https://github.com/haryeongseo-mod/HaRyeongSeoEnhanced/issues) 留言，並附上遊戲資料夾中的 `BepInEx\LogOutput.log` 檔案，這對找出原因很有幫助。

## 第三方程式

安裝檔案包含 BepInEx、Binarizer 外掛與 NAudio。各自的授權條款位於安裝檔案的 `licenses` 資料夾中。

## 關於本倉庫

本倉庫僅存放下載頁面、譯文檔案與發布版本。下載頁面位於 `site` 資料夾，譯文檔案位於 `Locale` 資料夾。模組本體的原始碼不公開。
