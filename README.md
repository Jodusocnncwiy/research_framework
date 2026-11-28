# Jodus研究架構互動實驗室

研究架構裡常常不只自變數和依變數。多出來的第三個變數，可能是**中介**、**調節**，也可能只是**控制**。本網頁以外送平台為情境，讓研究生先判斷變數角色，再動手畫出自己的研究架構。網頁會依架構即時產生研究假說、檢查架構是否合理，並建議適合的統計方法與要估計的方程式。

🔗 **線上使用**：https://jodusocnncwiy.github.io/research_framework/

## 適用對象

- 研究所「多變量分析」、「行銷研究」課程
- 正在撰寫研究計畫書或學位論文、需要整理研究架構與假說的研究生

## 單元內容

| 頁次 | 主題 | 重點 |
|---|---|---|
| 1 | 先猜一猜 | 5 個外送平台情境，判斷第三個變數是中介 M、調節 W 還是控制 C；作答後畫出正確架構圖 |
| 2 | 畫出架構 | 新增變數、拖曳、拉線建立影響或調節；即時「架構檢查」（角色錯置、循環、調節箭頭指錯地方等） |
| 3 | 假說怎麼寫 | 依架構自動產生直接效果、中介、調節、被調節的中介四種假說；四種句型、「哪句寫錯」練習、AI 寫作提示詞 |
| 4 | 統計方法 | 依架構與衡量方式（觀察變數／多題項量表）建議分析方法，自動列出要估計的方程式與要報告的數字 |
| 5 | 自我檢測 | 6 題選擇題，作答後立即顯示解析 |

每頁都有「動手試試」任務；研究所延伸內容放在虛線摺疊框，預設收起。

## 操作方式

**畫架構（第 2～4 頁共用左側畫布）**

- 在右側輸入變數名稱、選擇角色（X 自變數、M 中介變數、Y 依變數、W 調節變數、C 控制變數），按「放到畫布」
- **拖曳**變數調整位置；**點兩下**變數可改名
- 從變數右側的 **⊕** 拉線：拉到另一個變數＝影響；拉到某條路徑**中段的 H 標籤**＝調節那條路徑
- 觸控螢幕：按「點選連線」，先點起點變數，再點終點變數或路徑中段
- 點變數或箭頭後，可在右側修改角色、預期方向（正向／負向；強化／減弱）、操作型定義與理論依據
- 快捷鍵：`Ctrl+Z` 復原、`Ctrl+Y` 重做、`Del` 刪除、`Esc` 取消連線、`F` 全螢幕

**範本**：中介、調節、被調節的中介（含控制變數），以及清空畫布。

**假說頁**：可切換句中是否加入「顯著」；點一條假說，左圖以黃色標出對應路徑；可一鍵複製全部假說。

**匯出與存檔**

- 圖檔 PNG（黑白論文版或彩色簡報版）、向量圖 SVG（黑白，可直接插入 Word）
- 大綱 MD：變數定義、假說、架構檢查、方程式與 AI 提示詞
- 存檔／開啟：下載或載入 `.json`。瀏覽器會自動暫存目前的架構，但換電腦或交作業時請使用「存檔」

## 技術說明

- 單一 HTML 檔，原生 JavaScript＋SVG，不使用框架
- 外部只載入 Noto Sans TC 字型
- 以 1920×1080 的 16:9 畫布設計，依視窗等比例縮放，適合課堂投影；寬度小於 900px 或直式螢幕時自動改為手機版
- 假說、架構檢查與方法建議都在瀏覽器端即時產生，不傳送任何資料
- 離線使用：下載 `index.html` 後，直接用瀏覽器開啟即可（字型需連網，離線時改用系統字型）

## 資料說明

外送平台的變數與架構為教學用虛構情境，僅供課堂示範。請依自己的文獻與理論建立研究架構。

## 參考文獻

Cadario, R., Schley, D. R., & Fitzsimons, G. J. (2026). Brief commentary: Theory testing for differences in process—Hypothesizing, testing, and reporting comparisons between indirect effects. *Journal of Consumer Research*. Advance online publication. https://doi.org/10.1093/jcr/ucag011

Cheah, J.-H., Nitzl, C., Roldán, J. L., Cepeda-Carrión, G., & Gudergan, S. P. (2021). A primer on the conditional mediation analysis in PLS-SEM. *ACM SIGMIS Database: The DATABASE for Advances in Information Systems, 52*(SI), 43–100. https://doi.org/10.1145/3505639.3505645

Igartúa, J.-J., & Hayes, A. F. (2021). Mediation, moderation, and conditional process analysis: Concepts, computations, and some common confusions. *The Spanish Journal of Psychology, 24*, Article e49. https://doi.org/10.1017/SJP.2021.46

Schuler, M. S., Coffman, D. L., Stuart, E. A., Nguyen, T. Q., Vegetabile, B., & McCaffrey, D. F. (2025). Practical challenges in mediation analysis: A guide for applied researchers. *Health Services and Outcomes Research Methodology, 25*(1), 57–84. https://doi.org/10.1007/s10742-024-00327-4

Tibbe, T. D., & Montoya, A. K. (2022). Correcting the bias correction for the bootstrap confidence interval in mediation analysis. *Frontiers in Psychology, 13*, Article 810258. https://doi.org/10.3389/fpsyg.2022.810258

## 延伸學習

- [Jodus複迴歸互動實驗室](https://jodusocnncwiy.github.io/multiple-regression-lab/)
- [Jodus調節效果互動實驗室](https://jodusocnncwiy.github.io/moderation-lab/)
- [Jodus因素分析互動實驗室](https://jodusocnncwiy.github.io/factor-analysis-lab/)

## 版本紀錄

- **v02**（2026-11）：更名為「Jodus研究架構互動實驗室」；改為 5 頁教學結構（先猜一猜、畫出架構、假說怎麼寫、統計方法、自我檢測）；變數代號改用 X、M、Y、W、C；新增中介（間接效果）、被調節的中介假說，調節假說加入強化／減弱方向，修正「顯著的顯著影響」錯句；假說編號自動排序；新增架構檢查、方程式與方法建議；支援觸控；匯出黑白／彩色 PNG、SVG 與 JSON 存檔；React＋Babel＋Tailwind 改為原生 JavaScript＋SVG，採系列配色與 16:9 投影版面。
- **v01**（2026-07）：Jodus研究架構規劃大師（React 單頁應用程式）。

---

製作：Jodus｜Jodus 互動實驗室系列
