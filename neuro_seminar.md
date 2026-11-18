---
title: neuro_seminar

---

<style>
    .markdown-body {
        max-width: 1000px !important;
        margin: 0 auto;
    }
</style>

# 研究報告

> - Research Article · 2024
> - Artesunate improves learning and memory impairment in rats with vascular cognitive impairment by down-regulating the level of autophagy in cerebral cortex neurons
> - Wei et al. · Heliyon 10 (2024), e33068
> - [DOI: 10.1016/j.heliyon.2024.e33068](https://www.cell.com/heliyon/fulltext/S2405-8440(24)09099-6?_returnURL=https%3A%2F%2Flinkinghub.elsevier.com%2Fretrieve%2Fpii%2FS2405844024090996%3Fshowall%3Dtrue)

> [!Note]
> - Artesunate（青蒿琥酯，ART）能否透過調節大腦皮質神經元的 autophagy，改善 vascular cognitive impairment（VCI）造成的學習與記憶障礙？


## 1. 先理解研究背景：VCI 是什麼？
- Vascular cognitive impairment（血管性認知障礙） 是由腦血管相關因素造成的認知功能障礙
- 這篇論文特別關注一種病理狀態: Chronic cerebral hypoperfusion（CCH），慢性腦低灌流。也就是腦部長期獲得的血流不足。
- 作者提出的病理邏輯大致是：

```mermaid
flowchart TB
B[腦部血流長期不足]-->D[能量供應不足、氧化壓力增加]-->E[AMPK activation]-->F[自噬相關訊號與活動改變]-->G[神經元受損，認知功能下降]
```

- Autophagy（自噬）本身不是壞事
- 它是一種細胞內的 recycling system，透過 lysosome-dependent degradation 回收受損的蛋白質與胞器，維持細胞恆定
- 但作者認為，在慢性缺血缺氧的情況下，過度或失調的自噬可能加重神經元損傷。因此...

> [!Tip]
> - 如果 ART 能降低 VCI 狀態下過度活化的 autophagy，是否就能保護神經元並改善認知功能？🤔

## 2. 實驗設計：

- 這篇使用 Sprague-Dawley（SD）rats，透過手術建立 VCI 動物模型。

![Frontiers | From artery to memory: a comparative review of vascular cognitive impairment surgical models](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/Comparative_overview_of_commonly_used_surgical_models_of_vascular_cognitive_impairment_1104.webp)

- 他們使用 Bilateral common carotid artery occlusion（BCCAO），也就是雙側總頸動脈結紮
- 這會降低腦部血液供應，建立慢性腦低灌流模型
- 研究者將大鼠分成六組：

| Group      | 處理                      |
| ---------- | ----------------------- |
| Sham       | 假手術                     |
| Model      | BCCAO + vehicle         |
| ART        | BCCAO + artesunate      |
| 3-MA       | BCCAO + 3-methyladenine |
| Rapa       | BCCAO + rapamycin       |
| ART + Rapa | BCCAO + ART + rapamycin |

- 藥物每天以腹腔注射方式給予：
  - ART：50 mg/kg
  - 3-MA：30 mg/kg
  - Rapamycin：10 mg/kg
- 四週後進行行為測試與腦組織分析。
- 同時，研究者不只想知道 ART 有沒有改善認知功能，還想知道 autophagy 是否真的參與 ART 的作用機制
- 所以他們加入兩種藥物：
  - 3-MA：研究中作為 autophagy inhibitor。
  - Rapamycin：作為 autophagy inducer。



## 3. 他們用什麼方法評估？


| 層級 | 方法                                  | 想回答的問題              |
| -- | ----------------------------------- | ------------------- |
| 行為 | NOR、MWM                             | 學習與記憶是否改善？          |
| 組織 | H&E、Cresyl violet、TEM               | 神經元形態與胞器有沒有受損？      |
| 分子 | Immunofluorescence、IHC、Western blot | Autophagy 相關訊號是否改變？ |

### A. Novel Object Recognition（NOR）

![Two-Trial Novel Object Recognition Task](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/Novel_Object_Recognition_1104.png)

- 讓大鼠先熟悉兩個物體，之後將其中一個換成新的物體
- 如果大鼠具有正常的辨識記憶，通常會花較多時間探索新物體
- 作者使用的 recognition index：

$$RI=\frac{T_B}{T_A+T_B}\times100\%$$

- $T_A$ ：探索熟悉物體的時間。
- $T_B$ ：探索新物體的時間。

> [!Note]
> - 從底下的圖表，你發現了甚麼?

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/familiarization_period_and_movement_bias_in_NOR_experiment_in_mice--comparison_of_sham_model_and_ART_1104.png)

### B. Morris Water Maze（MWM）

![Morris Water Maze Test | BioRender Science Templates](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/Morris_Water_Maze_Test_1104.png)

- 讓大鼠在水池中尋找隱藏平台，評估空間學習與記憶。主要觀察：
  - Escape latency：找到平台需要多久。
  - Target quadrant time：在目標象限停留多久。
  - Platform crossings：穿越原平台位置的次數。

> [!Note]
> - 從底下的圖表，你發現了甚麼?

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/escape_latency_target_quadrant_time_and_platform_crossing_in_MWM_experiment_in_mice--comparison_of_sham_model_and_ART_1104.png)


## 4. 先看研究結果：ART 真的有效嗎？
- 有初步證據支持。
- 在 NOR 中，Model group 對新物體的探索比例下降，而 ART group 相較於 Model group 有改善。
- 在 MWM 中，ART group 的空間記憶表現也比 Model group 好，包括目標象限停留時間、穿越平台位置次數及尋找平台的時間。
- 而且作者觀察到，組間的游泳速度及可見平台測試沒有顯著差異，這降低了單純由運動能力或視覺障礙造成結果差異的可能性。



## 5. 接下來才是我們真正要研究的分子機制

- 把這篇論文的重點放在這條 signaling pathway：AMPK – mTOR – Autophagy axis

```mermaid
flowchart TD
A[AMPK activation<br>Energy stress sensor]-->B[ULK1 regulation / mTOR inhibition]-->C[Autophagy initiation<br>Beclin-1、LC3 等相關蛋白參與]
```

- 作者觀察到 AMPK phosphorylation ↓、mTOR phosphorylation ↑、autophagy-associated markers ↓
- 這篇實際測量的分子包括：

| Marker           | 代表意義                                |
| ---------------- | ----------------------------------- |
| p-AMPK / AMPK    | AMPK 磷酸化狀態                          |
| p-mTOR / mTOR    | mTOR 磷酸化狀態                          |
| Beclin-1         | Autophagy initiation 相關蛋白           |
| LC3B-I / LC3B-II | Autophagosome 形成相關指標                |
| P62 / SQSTM1     | Autophagy cargo receptor，也會受到自噬降解影響 |


## 染色切片
### H&E stain
- 在 H&E stain 上面，紅色箭頭標示的區域可看到一些細胞形態異常，例如: 
  - 核濃縮（nuclear condensation）
  - 細胞質顆粒化（cytoplasmic granulation）
  - 染色加深

> [!Note]
> - 這裡的 nuclear condensation 值得記一下。當細胞受到嚴重壓力或損傷時，可能出現 chromatin condensation（染色質凝集），使細胞核看起來變小、變深。
> - 它可以是細胞死亡相關形態變化的一種

### Nissl staining
- 在 Cresyl violet staining 上面: 

|Group|Nissl staining 的觀察|
|----|---|
|Sham|Nissl bodies 相對豐富，神經元形態較完整|
|Model|Nissl bodies 減少，細胞排列紊亂，部分神經元出現核濃縮，空腔出現|
|ART|相較 Model group，Nissl staining 的形態表現有所改善|

### Electron microscopy
- 在TEM的對比圖中，箭頭代表類似自噬體的結構出現

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/HE_staining(A)%2C_CV_staining(B)_and_Electron_microscopy(C)_results_of_brain_tissue_in_the_Sham_Model_and_ART_rat_groups_1104.png)

## 蛋白質標記
### Immunofluorescence
- 研究用了幾個標記蛋白...

|Marker|顏色|代表什麼|
|---|---|---|
|DAPI|藍色|與 DNA 結合的螢光染劑，主要用來標記細胞核|
|NeuN|綠色|常用的 neuronal marker，主要用來辨認神經元|
|LC3B|紅色|自噬相關蛋白質|

- 其中最重要的就是最下面的一排，也就是LC3B: 
  - Sham: 紅色 LC3B fluorescence 相對較弱
  - Model: 紅色訊號明顯增加，表示 LC3B immunoreactivity 上升
  - ART: 相較 Model group，紅色訊號減弱

> [!Important]
> - 作者的解釋: ART 可能透過調節 autophagy，改善 VCI 相關神經元損傷 

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/A_Expressions_of_LC3B(red)_and_NEUN(green)_in_brain_cortex_neurons_of_rats_in_Sham_Model_and_ART_group_1104.png)

### AMPK–mTOR signaling pathway
- 先認識這張圖的六個指標...

|Marker|功能|作者想觀察什麼？🤔|
|---|---|---|
|p-AMPK|磷酸化 AMPK|AMPK 的活化狀態|
|AMPK|總 AMPK 蛋白|作為 p-AMPK 的比較基準|
|p-mTOR|磷酸化 mTOR|mTOR 訊號狀態|
|mTOR|總 mTOR 蛋白|作為 p-mTOR 的比較基準|
|P62 / SQSTM1|Autophagy cargo receptor|自噬相關物質的運送與降解|
|Beclin-1|Autophagy initiation protein|自噬起始相關調控|

- 其中AMPK跟mTOR有總量跟磷酸化量的比較基準，因此整體的磷酸化，就以ratio的數據相互比較

#### AMPK: review
- AMP-activated protein kinase（AMPK） 是一種 serine/threonine protein kinase
- 它的工作是感測細胞能量狀態，例如：
  - ATP 充足：細胞能量狀態良好。
  - ATP 消耗增加：AMP、ADP 相對增加。
  - AMPK 被活化：細胞開始調整代謝，減少能量消耗並促進能量生成。
- AMPK 的活化與其 $\alpha$ -subunit 上的磷酸化有關，經典位點是 Thr172
- 當 Thr172 被磷酸化時，AMPK kinase activity 會增加

#### mTOR: review
- mTOR（mechanistic target of rapamycin） 是另一種 serine/threonine kinase
- 它可以形成不同的蛋白質複合體，其中我們最關注的是 **mTORC1 (mTOR complex 1)**
- mTORC1 主要負責整合營養、能量及生長訊號，調節...
  - Protein synthesis
  - Cell growth
  - Lipid synthesis
  - Autophagy inhibition
- 當 mTORC1 活性較高時，**通常會抑制 autophagy initiation**
- 而當 mTORC1 活性下降時，細胞比較容易啟動自噬。
- 也就是說: 

```mermaid
flowchart LR
A([AMPK<br>activation ↑])-->TSC([TSC2<br>activation])-->|導致|RhebI([Rheb<br>inhibition])-->|進而|ad

A-->Rp([Rapto<br>phosphorylation])-->|造成|mC1I([mTORC1<br>inhibition])-->|導致|ad{mTORC1<br>activity ↓}-->Auto(Autophagy<br>initiation ↑)

```

#### Beclin-1
- 他是 autophagy initiation 的重要調控蛋白，會參與形成 Class III PI3K complex
- 主要組成包括：
  - Beclin-1
  - VPS34（PIK3C3）
  - VPS15（PIK3R4）
- 這個複合體會產生 phosphatidylinositol-3-phosphate（PI3P）
- 這會幫助招募自噬膜形成所需的蛋白質
- 因此 phagophore 開始形成，逐漸包覆細胞內待降解的物質

#### P62
- 又稱 SQSTM1，是一種 autophagy cargo receptor
- 它會透過不同的結構域完成兩件重要工作：
  - UBA domain：辨識 ubiquitinated proteins
  - LIR motif：與 LC3 結合
- 因此它可以把需要降解的蛋白質帶到 autophagosome
- 這代表，當 autophagic degradation 增加時，帶貨的 P62 可能因為被一起降解而減少
- 反過來，如果 lysosomal degradation 受阻，P62 也可能堆積

#### 結果: 
- 作者觀察到：
  - VCI model 中 p-AMPK 增加
  - 同時 p-mTOR 減少
  - Beclin-1 增加、P62 減少
  - ART treatment 則讓這些變化往 Sham group 的方向恢復

> [!Important]
> - BCCAO-induced chronic cerebral hypoperfusion 可能透過 AMPK/mTOR signaling 調節 autophagy，而 ART 可以逆轉這些變化 😗

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/analysis_of_p-mTOR%2C_mTOR%2C_p-AMPK%2C_AMPK%2C_P62%2C_Beclin-1%2C_%CE%B2-actin_in_comparison_of_Sham_Model_and_ART_group_in_mice_1104.png)

## 行為實驗比較

> [!Tip]
> - 這些分子變化真的有讓大鼠的學習與記憶改善嗎... 🙂

- 讓我們複習六組老鼠的狀態...

| Group      | 處理                      |
| ---------- | ----------------------- |
| Sham       | 假手術                     |
| Model      | BCCAO + vehicle         |
| ART        | BCCAO + artesunate      |
| 3-MA       | BCCAO + 3-methyladenine |
| Rapa       | BCCAO + rapamycin       |
| ART + Rapa | BCCAO + ART + rapamycin |

- 這裡的設計非常重要
  - Rapamycin：抑制 mTORC1，通常會促進 autophagy。
  - 3-MA（3-methyladenine）：在這類實驗中常用來抑制 class III PI3K 相關的 autophagy initiation
- 所以作者不只是比較 ART 有沒有用，而是試著從相反方向操控自噬

### Navigation trial
- Y 軸 為 Latency time（找到隱藏平台所需時間）
- 時間越短，代表找到平台越快，通常表示空間學習表現越好
  - 正常的 Sham group 隨著訓練天數增加，找到平台的時間逐漸下降
  - Model group 則維持較長的 latency，表示學習隱藏平台位置的能力受損
  - Rapa 和 ART+Rapa 也沒有明顯改善，與 Model group 相近
  - 但 **3-MA group 的 latency 明顯下降**，表示牠們的空間學習表現有所改善

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/latency_period_for_finding_the_platform_during_the_navigation_trial_in_5_groups_of_mice_1104.png)

### Spatial probe trial
- 在 probe trial 中，研究者會把原本的隱藏平台移除，讓大鼠自由游泳
- 所以，如果牠記得平台原本的位置，就應該會花較多時間搜尋原平台所在的象限吧? 🤔

#### 在原平台所在象限停留的時間比例
- 也就是 figure I，可以發現... 
  - Sham：在目標象限停留比例最高
  - Model：明顯下降
  - Rapa：同樣下降
  - 3-MA：相較 Model 明顯改善
  - ART+Rapa：仍然維持低水平

#### 游泳經過原平台位置的次數
- 也就是 figure J，可以發現趨勢很像是 figure I，3-MA 組的 crossing 數量明顯高於 Model 組
- 這與 I 的結果互相支持

#### 找到平台位置所需時間
- figure K 的部分，target 點就是 probe "本來的位置"，只是此時 probe 已經去除
  - Sham：時間最短
  - Model：時間大幅增加
  - Rapa：同樣很長
  - 3-MA：相較 Model 明顯下降
  - ART+Rapa：仍然很長 💀🙂

> [!Important]
> - 這三個指標的結果方向相當一致: 3-MA 改善目標位置搜尋表現，而 Rapamycin 沒有改善 🐱

![image alt](https://raw.githubusercontent.com/Jacklyn301/2_image_bank/main/Percentage_of_time_spent_in_platform_quadrant_number_of_crossings_over_platform_location_and_latency_period_for_finding_the_platform_location_during_Morris_water_maze_spatial_probe_trail_in_5_groups_of_mice.png)