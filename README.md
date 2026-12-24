# 麻將保齡球｜手機打開就能玩的 3D 物理小遊戲

> Bowling with ten standing mahjong tiles as pins. Swipe up to throw, curve your swipe to hook the ball, and score extra for pairs and runs among the tiles you knock down. Physics by Rapier, sound by Tone.js, rendering by three.js. Made by Claude Opus 5.6.

球瓶換成 10 張麻將的保齡球。往上滑丟球，滑出弧線球會真的轉彎；打倒的牌湊成對子、順子再加分。打 5 局，計分跟保齡球一樣。

**直接玩（手機、電腦都可以，不用下載）：https://emilyduet.github.io/rapier-mahjong-bowling/**

影片：https://youtu.be/o0Ine9bVbbM

![全倒，牌飛起來](media/strike.jpg)

## 怎麼玩

1. 按住球（手指或滑鼠）左右移，選好位置。
2. 往上滑丟出去，滑得越快，球越快；滑出弧線，球會轉彎。
3. 倒下的牌湊成對子加 2 分、順子加 3 分。全倒和補中的算法跟保齡球一樣。

| 三連全倒 | 手機直式 |
|---|---|
| ![三連全倒](media/turkey.jpg) | ![手機直式](media/phone.jpg) |

## 我們的實測

- Claude Opus 5.6 做這一款花了 36 分 08 秒，輸出 119,750 個 token，遊戲程式 340 行。
- 手機尺寸：打完五局 131 分，五局都補中，每秒 60 格，0 個錯誤。
- 電腦尺寸：打完五局 136 分，兩次全倒，每秒 60 格，0 個錯誤。
- 怎麼丟最容易全倒（每種 100 顆，共 1600 顆）：慢慢丟直球 0%；中等力道直球中間 42%、轉彎偏一點 57%；用力轉彎偏一點 64%、直球中間 76%。只代表這款遊戲。
- 用電腦模擬的手機觸控（390x844）和滑鼠（1280x720）玩過，沒有在每一種實體手機上測過，有問題歡迎開 issue。

## 踩到的坑

- **六百多球，零次全倒**：麻將又矮又厚很難推倒。把牌改高改薄、排近一點，球加大。
- **球溝畫反**：變成兩根凸起來的水管，翻過來才對。
- **慢慢滑丟不出去**：起點一直被重設，修好了。

## 自己改

1. 按右上角 Code → Download ZIP，解壓縮。
2. 在資料夾裡開一個本機網站（直接點兩下 index.html 不行，瀏覽器會擋）：有 Python 就執行 `python -m http.server 8000`，再打開 http://localhost:8000 。
3. 把 `prompt.txt` 和 `KIT.md` 貼給 Claude Code，說你想改什麼。

網址加 `?demo=1` 會自動玩，加 `?perf=1` 會顯示 fps 和物理花的時間。

## 裡面有什麼

- `index.html`：整個遊戲
- `vendor/kit.js`：我們寫的小工具，把畫面、物理、聲音接起來（用法看 `KIT.md`）
- `prompt.txt`：給 Claude 的題目原文
- `design-notes.md`：Claude 做完自己寫的筆記
- `vendor/rapier`、`vendor/tone`、`vendor/three`：原專案的檔案和授權

## 授權

我們寫的部分採 [CC BY-NC 4.0](LICENSE)：歡迎玩、改、分享，請標示 EmilyDuet 並附上這個專案的連結，不可以商業使用。

[Rapier](https://github.com/dimforge/rapier.js)（Apache-2.0）、[Tone.js](https://github.com/Tonejs/Tone.js)（MIT）、[three.js](https://github.com/mrdoob/three.js)（MIT）照原專案的授權。這是個人研究作品，跟這三個專案沒有合作關係。

製作：[EmilyDuet](https://www.youtube.com/channel/UC3T-DiCgDp4_JdcTGE6ZIFQ)
