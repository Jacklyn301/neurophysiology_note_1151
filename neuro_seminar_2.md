---
title: neuro_seminar_2

---

# our report 🐱
> - title: MAD2B 在慢性應激與皮質酮誘發之抑鬱樣行為中的分子保護機制與 miR-29b-3p/GRM4 通路解析
> - article: [MAD2B Blunts Chronic Unpredictable Stress and Corticosterone Stimulation–Induced Depression-Like Behaviors in Mice](https://academic.oup.com/ijnp/article/26/2/137/6961157)

## Core Background & Key Terminology Deep Dive
- Major Depressive Disorder (MDD) 作為全球範圍內致殘率最高及引發自殺行為的主要精神疾病，其複雜的病理機制長期以來一直是神經生物學與精神藥理學研究的核心難題
- 臨床上，抑鬱症以 Anhedonia 與持久的 Depressed mood 為主要特徵
- 傳統的單胺類遞質假說雖推動了第一代與第二代抗抑鬱藥物的開發，但其起效延遲及約三分之一患者出現難治性抑鬱 (Treatment-resistant depression) 的現況，迫使學界重新審視抑鬱症的深層生化網絡
- 近年神經影像學與神經病理學研究證實，情緒與認知調控中樞——特別是 Hippocampus 和 Prefrontal cortex (PFC)——存在嚴重的結構萎縮與神經塑性障礙 (Disrupted neuroplasticity)

> [!Note]
> - 其中，Glutamate system 介導的突觸前與突觸後傳導異常，被視為引發突觸丟失及網絡功能障礙的關鍵驅動因素 🤔

### 專有名詞進行結構化拆解

#### MAD2B (Mitotic Arrest Deficient 2 Like 2 / Rev7 / MAD2L2)：
- MAD2B 屬於包含 HORMA 域 (HORMA domain) 的多元蛋白質相互作用模組蛋白。HORMA 域作為一種高可塑性的結構模組，賦予了 MAD2B 結合多種不同結構及功能蛋白的能力
- 既往功能定位： 在細胞生物學領域，MAD2B 作為 DNAP $\zeta$ 的關鍵亞基，參與 **DNA 跨損傷合成 (Translesion DNA synthesis)** [^1] 及雙鏈斷裂修復

<iframe src="https://Jacklyn301.github.io/molecular_model/3VU7_Crystal%20structure%20of%20REV1-REV7-REV3%20ternary%20complex.html" width="100%" height="500px"></iframe>

- 在細胞週期調控中，MAD2B 透過結合 Cdh1 競爭性**抑制後期促進複合物/細胞週期體（APC/C）的 E3 泛素聯結酵素活性**，從而維持後終末分化神經元 (Postmitotic neurons)的存活與樹突完整性
- 既往研究顯示 MAD2B 在大鼠皮質與海馬迴中高表達，參與高糖誘導的神經元凋亡及氧糖剝奪/再氧合（OGD/R）損傷

[^1]: https://www.jbc.org/article/S0021-9258(20)62882-4/fulltext


> [!Warning]
> - 目前的研究中，MAD2B 是否真正參與慢性應激引發的神經突觸塑性障礙及抑鬱表型，在此前尚屬未知

#### GRM4 (Glutamate Metabotropic Receptor 4)：
- III 組代謝型穀氨酸受體 (mGluR4)，主要定位於 Presynaptic terminal，作為自體受體 (Autoreceptor) 或異體受體 (Heteroreceptor) 發揮負反饋調控作用
- 激活或過表達突觸前 GRM4 會顯著抑壓突觸前神經遞質 (包括Glu、DA、GABA、5-HT) 的釋放能力，進而破壞海馬迴網絡的突觸可塑性
- 臨床病理數據與動物模型均顯示抑鬱症腦內 GRM4 轉錄量與蛋白水準顯著上調，其過度激活會加劇行為絕望，因此壓制 GRM4 的過度表達已被視為解壓突觸傳導抑制的新型抗抑鬱策略

<iframe src="https://Jacklyn301.github.io/molecular_model/7E9H_Cryo-EM%20structure%20of%20Gi-bound%20metabotropic%20glutamate%20receptor%20mGlu4.html" width="100%" height="500px"></iframe>

#### miR-29b-3p：
- MicroRNA 作為內源性非編碼 RNA，透過特異性識別標的 mRNA 的 3'-UTR 區域，引導 RISC 複合物進行 mRNA 降解或轉譯抑制
- **miR-29b-3p** 被證實能直接靶向負向調控 GRM4 的轉錄表達
- MAD2B 過表達能夠顯著上調 miR-29b-3p 的轉錄水平

#### CUS and CORT mode
- CUS 模式: 透過 5 週內無規律地交替施加 11 種生理與環境應激源，模擬人類社會生活中長期、不可預測的心理應激環境
- CORT 模式: 每日皮下注射高劑量外源性皮質酮 (20 mg/kg，21 days)，繞過上游心理應激直接模擬下視丘-腦下垂體-副腎皮質軸（HPA 軸）過度激活帶來的 Hypercortisolemia


## 看看實驗吧
### In Vivo Models
- 實驗對象： 成年WT C57BL/6J 雄性小鼠 (7–8 週齡)，採標準分籠與恆溫恆濕環境飼養

#### CUS 模型細節
- 採用 11 種嚴格標準化的 "壓力測試"，包含: 
  - $25^\circ\text{C}$ 溫水游泳 10 min
  - $18^\circ\text{C}$ 冷水游泳 6 min
  - 禁水禁食 12 h
  - 濕床單鋪墊 4 h
  - 平移搖床 30 min
  - 束縛 2 h
  - $45^\circ$ 籠傾斜 12 h
  - 日夜顛倒
  - 換籠 2 h
  - 夾尾 5 min
  - 撤除床單 12 h
- 每日隨機施加 2–3 種應激源，持續 5 週，且連續兩天不重複使用同種應激源，確保應激的不可預測性 

#### CORT 模型細節
- 每日固定時間皮下注射皮質酮 (20 mg/kg，溶於含 0.1% DMSO 與 0.1% Tween 80 的 0.9% saline) 連續給藥 21 天

#### Stereotactic Viral Injection
- 病毒載體： AAV8 腺相關病毒 (載體骨架：pAV-CMV-P2A-GFP，滴度：$2 \times 10^{13}\text{ U/mL}$ ）
   - 治療組 AAV8-MAD2B-OE-eGFP 
   - 對照組 AAV8-eGFP
- 定位於海馬迴的 Bregma後方 AP $-2.0\text{ mm}$、旁開 $ML \pm 2.68\text{ mm}$ 、深度 $DV -1.68\text{ mm}$ 。雙側海馬迴各微量注射 $1.0\text{ }\mu\text{L}$
- 注射速率控制為 $20\text{ nL/min}$ 
- 注射完成後留針 $10\text{ min}$ 以防止病毒液逆流

#### 組織切片
- 病毒定位注射 3 週後進行冷凍切片螢光檢測，確認海馬迴轉染效率與穩定表達後，便開始啟動為期 5 週的 CUS 或 21 天的 CORT 造模及後續行為學測試。
* 行為學測試矩陣與臨床意義：

|測試項目|實驗操作|臨床抑鬱表型|
|---|---|---|
|**Sucrose Preference Test, SPT**|• 經 24 h 純水與 24 h 1% 糖水適應後，禁水 24 h，測試 12 h 糖水與純水消耗量 <br>• $\frac{\text{糖水消耗量}}{\text{糖水消耗量}} + \text{純水消耗量} \times 100\%$ <br>• 偏好率 <60\% 定義為無偏好。每組樣本數 $n = 7\text{--}8$ (CUS) 或 $n = 8\text{--}9$ (CORT) |Anhedonia: 評估個體對 Reward responsiveness 反應性喪失|
|**Forced Swimming Test, FST**|• 將小鼠置於透明圓柱體 (高 30 cm、直徑 15 cm、水深 20 cm、水溫 $24^\circ\text{C}$ )測試 6 min<br>• SuperMaze 自動追蹤系統記錄後 5 min 內小鼠停止抗爭的 "不動時間 (Immobility time)" |Behavioral Despair: 評估小鼠在無法逃脫的應激環境中產生的消極心態|
|**Tail Suspension Test, TST**|• 醫用膠帶貼於小鼠尾端後三分之一處，將其懸掛於距底部 15 cm 處測試 6 min<br>• 記錄後 5 min 內肢體停止掙扎的不動時間<br>• 每組樣本數與 FST 一致|Behavioral Despair|
|**Fatigue Rotarod Test**|• 小鼠置於旋轉棒上，轉速在 5 min 內從 $4\text{ rpm/min}$ 等速勻加速至 $40\text{ rpm/min}$ <br>• 記錄跌落潛伏期 (Latency to fall)|運動功能對照： 評估小鼠基礎自主運動能力與肌肉耐力，嚴謹排除基因干預或應激導致的運動障礙對 FST/TST 不動時間的偽陽性干擾。

### In Vitro Models
- 取 SD 大鼠胚胎（E16–E18）海馬迴組織，經 0.25% Trypsin 在 $37^\circ\text{C}$ 下消化 $8\text{ min}$ 
- 終止消化後離心鋪板於經 $0.1\text{ mg/mL}$ Poly-D-lysine 塗佈的 6 孔板中。採用 Neurobasal 培養基培養 6 天 (DIV 6) 備用
- 使用重組慢病毒 (**LV-MAD2B-OE-eGFP 與 LV-eGFP**，滴度 $1 \times 10^8\text{ U/mL}$ ) 轉染神經元 $3\text{ days}$
- 隨後給予皮質酮 CORT $100\text{ }\mu\text{M}$ 刺激 $24\text{ h}$ 構建細胞應激模型

#### 統計學檢定
- Western-blot (in vivo 跟 in vitro) 分析採用 $\alpha\text{-Tubulin}$ 作為蛋白質載量對照 (Loading control)，定量分析樣本數 $n = 6$
- qPCR mRNA 分析採用 $\beta\text{-actin}$ 作為內參標定
- miRNA 分析採用 U6 作為內參標定 ( $n = 6\text{--}7$ )
- 所有數據均以 $Mean \pm SEM$ 呈現，統計檢定採用 2-tailed unpaired t-test 或 2-way ANOVA

## result
### 逐層評估
#### 抑鬱小鼠海馬迴中 MAD2B 表現顯著下調
- Western-blot: 在 CUS 5 週及 CORT 21 天造模成功後，Western-blot 數據（n = 6 mice/group）顯示，模型小鼠海馬迴組織中 MAD2B 蛋白質表達量較 Control 組出現極顯著的下降
  - 在 CUS 組中，MAD2B 蛋白表達量降低至對照組的約 55%（(Figure 1A–B), P < 0.01）
  - 而在 CORT 注射組中，MAD2B 蛋白降解更為顯著，降至對照組的約 40%（(Figure 1C–D), P < 0.0001）
- 該數據確立了海馬迴 MAD2B 的內源性缺失與應激引發的抑鬱表型之間存在強烈且穩定的病理相關性


#### MAD2B overexpress
- AAV8 轉染: 海馬迴立體定位微量注射 AAV8-MAD2B-OE-eGFP 3 週後，Western-blot 證實海馬迴 MAD2B 蛋白質表達量達到 AAV8-eGFP 對照組的近 3 倍（(Figure 2B–C), n = 6, P < 0.001）
- CUS 模型中的完全阻斷效應： 行為學測試結果（n = $7\text{--}8$ mice/group）顯示：

##### SPT
- CUS 應激顯著降低了對照病毒組小鼠的糖水偏好率（Control vs CUS (AAV8-eGFP), P < 0.01）
- 過表達 MAD2B 完全阻斷了 CUS 引發的糖水偏好下降，且 CUS (AAV8-MAD2B-OE-eGFP) 組的糖水偏好顯著高於 CUS (AAV8-eGFP) 組（(Figure 2F), P < 0.05）。

##### FST
- CUS 導致 AAV8-eGFP 組不動時間顯著延長（Control vs CUS, P < 0.01）
- MAD2B 過表達則顯著降低了此一行為，不動時間大幅縮短（(Figure 2G), P < 0.05）

##### TST
- CUS 造模引起不動時間增加（Control vs CUS, P < 0.05）
- MAD2B 過表達表現出極顯著的 rescue 效應（CUS (AAV8-eGFP) vs CUS (AAV8-MAD2B-OE-eGFP), (Figure 2H), P < 0.001）

---

- CORT 模型中的顯著緩解效應： 在長期 CORT 給藥模型中（n = 8\text{--}9 mice/group）：

##### SPT
- CORT 給藥極顯著地降低了糖水偏好（Control vs CORT (AAV8-eGFP), P < 0.0001）
- MAD2B 過表達雖然未能將糖水偏好完全恢復至正常基線，但相較於 CORT (AAV8-eGFP) 組實現了顯著的救援緩解（(Figure 3C), P < 0.001）。

##### FST and TST
- CORT 給藥大幅誘發了behavioral despair （Control vs CORT (AAV8-eGFP) 在 FST 與 TST 中均為 P < 0.0001）
- 海馬迴過表達 MAD2B 則極顯著地縮短了 CORT 小鼠在 FST（(Figure 3D), P < 0.0001）及 TST（(Figure 3E), P < 0.0001）中的不動時間

> [!Important]
> - 在未經 CUS 或 CORT 刺激的生理狀態下，海馬迴過表達 MAD2B 不改變小鼠的 SPT、FST 與 TST 行為
> - 疲勞轉輪測試顯示各組間跌落潛伏期無任何統計學差異（Supplementary Figure 1I–J, Supplementary Figure 2A–B）
> - 證實 MAD2B 的抗抑鬱救回效應完全排除了一般性神經興奮或運動能力改變的偽影

## but why?? 🤔
### 機制探討一：MAD2B 作用獨立於糖皮質素受體 (GR)，但特異性負向調控 GRM4
- 雖然 CUS 與 CORT 處置均顯著下調了海馬迴 GR mRNA 轉錄（Supplementary Figure 3A–B），但 MAD2B 過表達既不改變基礎狀態下的 GR 轉錄，也無法逆轉應激導致的 GR 下降，說明 **MAD2B 的抗抑鬱機制不依賴於古典糖皮質素受體通路**
- qPCR 數據（n = 6 mice/group）顯示，CUS 與 CORT 處置均誘發了海馬迴 GRM4 mRNA 轉錄水平的異常顯著上調（Control vs CUS, (Figure 4A), P < 0.01；Control vs CORT, (Figure 4B), P < 0.05）
- 關鍵的是，海馬迴過表達 MAD2B 在 CUS 與 CORT 應激下，均極顯著地抑制了 GRM4 基因的異常上調，將其壓制在低於正常對照組的水準（(Figure 4A–B), P < 0.0001）。

### 機制探討二：初級神經元中 MAD2B、miR-29b-3p 與 GRM4 的調控軸鏈
- 初級海馬迴神經元經 $100\text{ }\mu\text{M}$ CORT 處理 $24\text{ h}$ 後，Western-blot（n = 6）證實 MAD2B 蛋白表達量顯著下降（(Figure 5A–B), P < 0.05）
- 而突觸前蛋白 GRM4 表達量顯著升高（(Figure 5C–D), P < 0.01）
- 轉染 LV-MAD2B-OE-eGFP 可使初級神經元 MAD2B mRNA 提升近 5.5 倍（(Figure 6B), n = 7, P < 0.0001），並引發 GRM4 mRNA 顯著下調（(Figure 6C), n = 7, P < 0.001） 
- 對已知調控 GRM4 的四個候選 miRNAs 進行定量分析（n = 7）: 
  - miR-29b-3p
  - miR-335
  - miR-328-3p
  - miR-370-3p
- 結果顯示過表達 MAD2B 僅**特異性地提升了 miR-29b-3p** 的表達水準（(Figure 7A), P < 0.0001），而其餘三個 miRNAs 均未出現統計學變化（(Figure 7B–D)）。
- 在 CORT 刺激的神經元中，轉染 LV-eGFP 導致 MAD2B 與 miR-29b-3p 轉錄量劇烈下降，同時 GRM4 mRNA 顯著飆升
- 然而過表達 MAD2B 成功逆轉了 CORT 引起的 miR-29b-3p 抑壓（(Figure 8B), n = 7, P < 0.0001），並極顯著地阻斷了 GRM4 mRNA 的異常上調（(Figure 8C), n = 7, P < 0.0001）。

### 數據重點提煉清單

|選項|重點整理|
|---|---|
|病理相關性|CUS 與 CORT 應激誘導海馬迴 MAD2B 蛋白質表達量分別顯著下調約 45% 與 60% ((Figure 1A–D), WB, n = 6)|
|行為學rescue|海馬迴 AAV8-MAD2B-OE 完全阻斷 CUS 引發的anhedonia (SPT, P < 0.05) 與behavioral despair (TST, P < 0.001) ((Figure 2F–H), $n = 7\text{--}8$ )；並顯著緩解 CORT 誘發的抑鬱樣行為 ((Figure 3C–E), $n = 8\text{--}9$ )
|受體調控特異性|MAD2B 作用不依賴於 GR (Supplementary Figure 3)，但能將應激誘發的海馬迴 GRM4 mRNA 上調極顯著地阻斷與抑壓 ((Figure 4A–B), qPCR, n = 6, P < 0.0001)|
|轉錄後調控軸鏈|初級神經元中 MAD2B 特異性驅動 miR-29b-3p 轉錄上調 ((Figure 7A), qPCR, n = 7, P < 0.0001)，在 CORT 應激下維持 miR-29b-3p 高表達，從而負向下調 GRM4 mRNA ((Figure 8A–C), qPCR, n = 7, P < 0.0001)|

## 作者結論
- 本研究作者成功將一系列體內與體外實驗數據昇華為全新的神經生物學病理假說，首次揭示了 HORMA 域蛋白 MAD2B 在中樞神經系統中作為神經塑性保護分子的關鍵功能，將傳統細胞週期調控因子與現代抑鬱症穀氨酸假說有機結合

### 路徑模型總結
- 作者構建了嚴密的抑鬱症病理與保護分子軸線模型：

```mermaid
flowchart LR
A([環境 / 藥理應激<br>CUS / CORT])-->B([海馬迴神經元<br>MAD2B 降解 / 下調])-->C([miR-29b-3p<br>轉錄抑制])-->D([突觸前 GRM4<br>表現解抑壓])-->E([抑鬱樣行為 💀])
```

- 反之，透過海馬迴基因干預補充 MAD2B，可驅動下游 miR-29b-3p 表達，進而在轉錄後水平精準壓制 GRM4 的過度表達，消除 mGluR4 對突觸前遞質釋放的過度抑制，進而修復海馬迴突觸可塑性，發揮強效的抗抑鬱保護與救援效應。

### CUS 與 CORT 模式rescue程度
- 在行為學 rescue 實驗中，海馬迴過表達 MAD2B 能完全預防（Prevented）CUS 引發的 anhedonia 與 behavioral
- 但對 CORT 給藥引發的抑鬱表型僅表現為顯著緩解/減弱（Partially attenuated），為什麼?

> 本導師從精神藥理學與模型病理機制角度對此差異進行深層解析... 🐱

##### 全身藥理學應激 vs 全局生理適應的差異
- CUS 模式包含多種交替出現的環境與心理應激，其引發的 HPA 軸激活具有生理波動性
- 而每日 20 mg/kg 外源性 CORT 皮下注射屬於持續性的高劑量藥理學暴露，會對全身系統及腦內多個區域（如PFC、amygdala、hypothalamus）產生直接且劇烈的糖皮質激素毒性

##### 神經環路與靶點覆蓋局限
- AAV8 病毒微量注射僅精準作用於 hippocampus 區域
- 但是 CORT 導致的慢性高皮質醇血症會引發 PFC 及 amygdala 的神經元結構損傷
- 單一海馬迴分子的過表達難以完全抵消全身性高 CORT 帶來的全腦性神經網絡病理改變

##### 時間累積效應與個體變異
- 長期 CORT 注射在小鼠體內會引發具備時間依賴性的多器官病理累積效應（Time-dependent accumulation）
- 動物個體間對外源性激素的代謝率與生理敏感度存在變異
- 這使得 CORT 模式下的救回效應相較於 CUS 呈現出部分緩解的特徵

### 臨床標的開發潛力
- 現有 SSRIs 等傳統抗抑鬱藥物普遍存在起效慢、無反應率高的問題。MAD2B / miR-29b-3p / GRM4 通路直接調控穀氨酸能突觸傳導，作用於突觸可塑性修復的核心環節，為開發具快速起效潛力的新型標靶藥物提供了理論基礎。
- 鑑於直接干預 MAD2B 大分子蛋白可能影響細胞週期或 DNA 修復，臨床轉化可聚焦於下游分子——例如開發 miR-29b-3p 的核酸加強劑（Agomir）或小分子 mGluR4 選擇性拮抗劑，以精準下調突觸前 GRM4 的功能，展現出高度的臨床藥理學可行性。

### 未解問題...（導師級學術洞察）😏
- 慢性應激究竟透過何種上游信號（例如特定泛素 E3 聯結酵素、AMPK 磷酸化調控或表觀遺傳修飾）引發海馬迴神經元內 MAD2B 蛋白質的迅速下調與降解？原著論文尚未解答此關鍵的啟動環節
- MAD2B 作為 HORMA 域蛋白，本質上是一個蛋白質-蛋白質相互作用模組，缺乏直接結合 DNA 或 RNA 的結構域（RBD）。所以MAD2B 如何調控 miR-29b-3p 的表達？
- 作者提出der生化假設: 
  - MAD2B 極可能透過其 HORMA 域結合特定的轉錄因子（如 Single-minded 2 或 Elk-1）或染色質重塑複合物（Epigenetic remodelers），進而間接反式激活（Transactivate）miR-29b-3p 的啟動子
  - 這一詳細的生化調控細節仍需未來的 Co-IP、ChIP-qPCR 及雙螢光素酶報告基因實驗加以釐清
