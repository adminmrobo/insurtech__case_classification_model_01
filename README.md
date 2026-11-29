**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (번역 예정)

---
<a id="ko"></a>
# AI(인공지능) x 비즈니스 #1 인슈어테크_01_분류모델

보험사 보상 센터에 쌓인 여행자보험 가입 기록 63,326건으로, 보험금을 청구할 고객을 미리 가려내는 분류 모델을 만드는 인터랙티브 교재입니다. 버튼만 눌러 따라 하고, 같은 코드를 Google Colab에서 그대로 실행할 수 있습니다. 결측값·이상치 처리 → 모델 다섯 개 비교 → 임계값과 비용 → 최고 모델을 조건문으로 옮기는 대리모델 → 판정 앱까지 여섯 편입니다.

- 글: 글 · 안상선 ((주)M-Robo 대표)
- 라이선스: CC BY-NC 4.0 (코드·글·그림). 데이터는 원 출처의 조건을 따릅니다.
- 공개 주소: https://adminmrobo.github.io/ai-biz-insurtech-01/ (저장소 이름은 작가가 정함)

## 언어

| 언어 | 폴더 | 상태 |
|---|---|---|
| 한국어 | `/` | 원본 |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | 번역 예정 (캐릭터 그림을 넣은 뒤 한 번에) |

페이지 오른쪽 위 언어 상자로 고릅니다. 선택은 브라우저에 기억되고(`it1_lang`), 주소에 `?lang=xx`를 붙여도 됩니다. 아직 없는 언어판은 고르면 안내만 나오고 한국어판에 머뭅니다.

## 편 목록

| 편 | 파일 | 제목 | 유형 |
|---|---|---|---|
| 1 | `1_claim_question.html` | 청구는 1.5%: 정확도의 함정 | 해설형 · 확인 문제 4 |
| 2 | `2_data_cleaning.html` | 지우지 말고 고친다: 결측값과 이상치 | 방법형 · 확인 문제 3 |
| 3 | `3_five_models.html` | 모델 다섯, 경계 다섯 | 애니메이션형 · 확인 문제 4 · 가이드라인 |
| 4 | `4_threshold_lab.html` | 임계값과 비용 실험실 | 실험실형 · 확인 문제 3 · 실험 과제 4 |
| 5 | `5_surrogate_tree.html` | 최고 모델을 흉내 내는 나무 | 해설형 · 확인 문제 4 |
| 6 | `6_judge_app.html` | 기준서가 곧 판정: 청구 판정 앱 | 정리형 · 확인 문제 4 · 가이드라인 |

처음 화면 `index.html` · 교육자용 정답 `answers.html` (#a1 … #a6)

## 폴더

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## 데이터

- **실제 공개 학습용 데이터**입니다(Travel Insurance, 63,326행 × 11열). 원본: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- 이 시리즈는 **가상 데이터를 만들거나 데이터를 증강(SMOTE 등)하지 않습니다.** 불균형(청구 1.46%)은 `class_weight='balanced'`와 임계값으로 다룹니다.
- 열: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim(맞힐 대상)
- 처리(2편, `code/common.py`의 `clean()`): Gender 결측 → Unknown · Duration ≤ 0 → 22(중앙값), > 731 → 731 · Age > 100 → 36(중앙값) · Net Sales 상·하위 0.1% → −112 ~ 399.6 · Commission 상위 0.1% → 186.71 · Destination 상위 10개국 + OTHER. 행은 지우지 않습니다.
- 나누기: 층화 80:20, `random_state=42` → 학습 50,660(청구 742) / 시험 12,666(청구 185). `data/split.csv`에 행 번호별로 기록.
- 기준선(“모두 청구 없음”): 시험 정확도 98.54%, 재현율 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## 주의

교육용 예시이며 보험 가입·보험료·보상에 대한 조언이 아닙니다. 실제 보험 심사와 보험료 산정은 감독 규정과 계리 기준을 따릅니다. 특정 집단에 불리한 특성(예: 성별·나이)의 사용은 금지되거나 제한될 수 있습니다.

---

<a id="en"></a>

**[Korean](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (translation planned)

---
<a id="ko"></a>
# AI (Artificial Intelligence) x Business #1 Insurtech_01_Classification model

An interactive course that builds a classification model to identify, in advance, the customers likely to file an insurance claim, using 63,326 travel insurance records accumulated at an insurer's claims center. You follow along with button presses alone, and the same code runs as-is in Google Colab. It has six chapters: handling missing and outlying values → comparing five models → thresholds and costs → a surrogate model that moves the best model into conditional rules → a verdict app.

- Written by: Ahn Sangsun (CEO, M-Robo Inc.)
- License: CC BY-NC 4.0 (code, text, figures). The data follows the conditions of its original source.
- Public address: https://adminmrobo.github.io/ai-biz-insurtech-01/ (the repository name is chosen by the author)

## Language

| Language | Folder | Status |
|---|---|---|
| 한국어 | `/` | Original |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Translation planned (all at once after the character images are added) |

Choose from the language box at the top right of the page. The choice is remembered in the browser (`it1_lang`), and you can also add `?lang=xx` to the address. If you select a language version that does not exist yet, only a notice appears and you stay on the Korean version.

## Episode list

| Episode | Files | Title | Type |
|---|---|---|---|
| 1 | `1_claim_question.html` | Claims are only 1.5%: the trap of accuracy | Explanation type · 4 check questions |
| 2 | `2_data_cleaning.html` | Fix, don't delete: missing values and outliers | Method type · 3 check questions |
| 3 | `3_five_models.html` | Five models, five boundaries | Animation type · 4 check questions · guidelines |
| 4 | `4_threshold_lab.html` | Threshold & cost lab | Lab type · 3 check questions · 4 experiment tasks |
| 5 | `5_surrogate_tree.html` | The tree that imitates the best model | Explanation type · 4 check questions |
| 6 | `6_judge_app.html` | The rulebook is the judgment: claim judgment app | Summary type · 4 check questions · guidelines |

Home page `index.html` · instructor answers `answers.html` (#a1 … #a6)

## Folder

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## Data

- **Real, publicly available teaching data** (Travel Insurance, 63,326 rows × 11 columns). Source: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- This series **does not create synthetic data or augment the data (e.g., SMOTE).** The imbalance (1.46% claims) is handled with `class_weight='balanced'` and thresholds.
- Columns: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (the prediction target)
- Processing (Episode 2, `clean()` in `code/common.py`): Gender missing → Unknown · Duration ≤ 0 → 22 (median), > 731 → 731 · Age > 100 → 36 (median) · Net Sales top and bottom 0.1% → −112 to 399.6 · Commission top 0.1% → 186.71 · Destination top 10 countries + OTHER. No rows are deleted.
- Split: stratified 80:20, `random_state=42` → train 50,660 (742 claims) / test 12,666 (185 claims). Recorded per row number in `data/split.csv`.
- Baseline ("no claim for everyone"): test accuracy 98.54%, recall 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Caution

This is an educational example and not advice on buying insurance, insurance premiums, or claims. Actual insurance underwriting and premium setting follow supervisory regulations and actuarial standards. Using features that disadvantage specific groups (e.g., gender or age) may be prohibited or restricted.

---

<a id="zh"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (번역 예정)

---
<a id="ko"></a>
# AI（人工智能）x 商业 #1 保险科技_01_分类模型

这是一本交互式教材，用保险公司理赔中心积累的63,326条旅行保险投保记录，构建一个提前筛选出将会理赔的客户的分类模型。只需点按钮跟着做，同样的代码也能在 Google Colab 中原样运行。共六篇：缺失值·异常值处理 → 比较五个模型 → 阈值与成本 → 把最佳模型改写成条件语句的代理模型 → 判定应用。

- 撰文：撰文 · Ahn Sangsun（M-Robo 公司 CEO）
- 许可协议：CC BY-NC 4.0（代码、文字、图片）。数据遵循原始来源的条件。
- 公开地址：https://adminmrobo.github.io/ai-biz-insurtech-01/（仓库名由作者决定）

## 语言

| 语言 | 文件夹 | 状态 |
|---|---|---|
| 한국어 | `/` | 原文 |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | 翻译计划中（加入角色图片后一次完成） |

在页面右上角的语言框中选择。选择会记录在浏览器中（`it1_lang`），也可以在网址后加上 `?lang=xx`。选择尚未提供的语言版本时只会显示提示，并停留在韩文版。

## 集目录

| 集 | 文件 | 标题 | 类型 |
|---|---|---|---|
| 1 | `1_claim_question.html` | 索赔只占 1.5%：准确率的陷阱 | 讲解型 · 确认题 4 |
| 2 | `2_data_cleaning.html` | 不删，而是修正：缺失值与异常值 | 方法型 · 确认题 3 |
| 3 | `3_five_models.html` | 五个模型，五种边界 | 动画型 · 确认题 4 · 指南 |
| 4 | `4_threshold_lab.html` | 阈值与成本实验室 | 实验室型 · 确认题 3 · 实验作业 4 |
| 5 | `5_surrogate_tree.html` | 模仿最佳模型的决策树 | 讲解型 · 确认题 4 |
| 6 | `6_judge_app.html` | 标准即判定：索赔判定应用 | 总结型 · 确认题 4 · 指南 |

首页 `index.html` · 教育者答案 `answers.html`（#a1 … #a6）

## 文件夹

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## 数据

- 这是**真实的公开学习用数据**（Travel Insurance，63,326行 × 11列）。原始来源：https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- 本系列**不生成虚拟数据，也不做数据增强（如 SMOTE）**。不平衡（索赔 1.46%）通过 `class_weight='balanced'` 和阈值来处理。
- 列：Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim（预测目标）
- 处理（第 2 集，`code/common.py` 中的 `clean()`）：Gender 缺失 → Unknown · Duration ≤ 0 → 22（中位数），> 731 → 731 · Age > 100 → 36（中位数） · Net Sales 上下 0.1% → −112 ~ 399.6 · Commission 上 0.1% → 186.71 · Destination 取前 10 个国家 + OTHER。不删除任何行。
- 划分：分层 80:20，`random_state=42` → 学习 50,660（索赔 742）/ 测试 12,666（索赔 185）。按行号记录在 `data/split.csv` 中。
- 基准线（“全部回答无索赔”）：测试准确率 98.54%，召回率 0%。
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## 注意

这是教学用示例，不构成关于投保、保费或理赔的建议。实际的保险审核与保费计算遵循监管规定和精算标准。使用会对特定群体不利的特征（例如性别、年龄）可能被禁止或受到限制。

---

<a id="ja"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (번역 예정)

---
<a id="ko"></a>
# AI（人工知能）× ビジネス #1 インシュアテック_01_分類モデル

保険会社の保険金センターに蓄積された旅行者保険の加入記録63,326件を使い、保険金を請求する顧客を事前に見分ける分類モデルを作るインタラクティブ教材です。ボタンを押すだけで追え、同じコードをGoogle Colabでそのまま実行できます。欠損値・外れ値の処理 → モデル五つの比較 → 閾値とコスト → 最良モデルを条件文に移す代理モデル → 判定アプリまで六話です。

- 文: 文 · Ahn Sangsun（株式会社M-Robo 代表）
- ライセンス: CC BY-NC 4.0（コード・文・図）。データは原出典の条件に従います。
- 公開アドレス: https://adminmrobo.github.io/ai-biz-insurtech-01/（リポジトリ名は作者が決めたもの）

## 言語

| 言語 | フォルダ | 状態 |
|---|---|---|
| 한국어 | `/` | 原本 |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | 翻訳予定（キャラクターの絵を入れた後にまとめて） |

ページ右上の言語ボックスで選びます。選択はブラウザに記憶され（`it1_lang`）、アドレスに `?lang=xx` を付けることもできます。まだない言語版を選ぶと案内が出て、韓国語版に留まります。

## 話の一覧

| 話 | ファイル | タイトル | 種類 |
|---|---|---|---|
| 1 | `1_claim_question.html` | 請求は1.5%：正解率の罠 | 解説型 · 確認問題4 |
| 2 | `2_data_cleaning.html` | 消さずに直す：欠損値と外れ値 | 方法型 · 確認問題3 |
| 3 | `3_five_models.html` | モデル五つ、境界五つ | アニメーション型 · 確認問題4 · ガイドライン |
| 4 | `4_threshold_lab.html` | 閾値とコストの実験室 | 実験室型 · 確認問題3 · 実験課題4 |
| 5 | `5_surrogate_tree.html` | 最良モデルをまねる木 | 解説型 · 確認問題4 |
| 6 | `6_judge_app.html` | 基準書がそのまま判定：請求判定アプリ | まとめ型 · 確認問題4 · ガイドライン |

トップ画面 `index.html` · 教育者用の正解 `answers.html`（#a1 … #a6）

## フォルダ

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## データ

- **実際に公開されている学習用データ**です（Travel Insurance、63,326行 × 11列）。原本: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- このシリーズは**仮想データを作ったり、データを水増し（SMOTEなど）したりはしません。** 不均衡（請求1.46%）は `class_weight='balanced'` と閾値で扱います。
- 列: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim（当てる対象）
- 処理（2話、`code/common.py` の `clean()`）: Gender欠損 → Unknown · Duration ≤ 0 → 22（中央値）、> 731 → 731 · Age > 100 → 36（中央値） · Net Sales 上下位0.1% → −112 〜 399.6 · Commission 上位0.1% → 186.71 · Destination 上位10か国 + OTHER。行は削除しません。
- 分け方: 層化80:20、`random_state=42` → 学習 50,660（請求742）/ 試験 12,666（請求185）。`data/split.csv` に行番号ごとに記録。
- 基準線（「すべて請求なし」）: 試験の正解率98.54%、再現率0%。
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## 注意

教育用の例であり、保険加入・保険料・保険金についての助言ではありません。実際の保険審査と保険料算定は監督規定と数理基準に従います。特定の集団に不利な特徴（例：性別・年齢）の利用は、禁止または制限される場合があります。

---

<a id="uz"></a>

**[Koreyscha](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (tarjima kutilmoqda)

---
<a id="ko"></a>
# AI(sun'iy intellekt) x Biznes #1 Insurtech_01_tasnif modeli

Sug'urta kompaniyasining zarar boshqarmasida to'plangan 63,326 ta sayohat sug'urtasi yozuvi asosida, sug'urta puli da'vo qiladigan mijozlarni oldindan ajratadigan tasniflash modelini yaratadigan interaktiv qo'llanma. Tugmalar bosib kuzatasiz, xuddi shu kodni Google Colab'da to'g'ridan-to'g'ri ishga tushirishingiz mumkin. Yetishmayotgan qiymatlar va chetga chiqqan qiymatlarni hal qilish → beshta modelni solishtirish → chegara va xarajat → eng yaxshi modelni shartli operatorlarga o'tkazadigan vakil model → hukm ilovasi — jami olti qism.

- Matn: Ahn Sangsun (M-Robo kompaniyasi rahbari)
- Litsenziya: CC BY-NC 4.0 (kod, matn, rasmlar). Maʼlumot asl manba shartlariga boʻysunadi.
- Ochiq manzil: https://adminmrobo.github.io/ai-biz-insurtech-01/ (omborning nomini muallif belgilagan)

## Til

| Til | Jild | Holat |
|---|---|---|
| 한국어 | `/` | Asl |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Tarjima kutilmoqda (xarakter rasmlari qoʻyilgach, bir vaqtda) |

Sahifaning oʻng yuqorisidagi til qutisidan tanlang. Tanlov brauzerda saqlanadi (`it1_lang`), manzilga `?lang=xx` qoʻshsa ham boʻladi. Hali tayyor boʻlmagan til tanlansa, faqat xabar chiqadi va koreyscha versiyada qolinadi.

## Boblar roʻyxati

| Bob | Fayllar | Sarlavha | Turi |
|---|---|---|---|
| 1 | `1_claim_question.html` | Da'vo 1.5%: aniqlik tuzogʻi | Tushuntirish · tekshiruv savollari 4 |
| 2 | `2_data_cleaning.html` | Oʻchirmang, tuzating: boʻsh qiymatlar va chetga chiquvchilar | Usul · tekshiruv savollari 3 |
| 3 | `3_five_models.html` | Besh model, besh chegara | Animatsiya · tekshiruv savollari 4 · qoʻllanma |
| 4 | `4_threshold_lab.html` | Chegara va xarajat laboratoriyasi | Laboratoriya · tekshiruv savollari 3 · tajriba vazifalari 4 |
| 5 | `5_surrogate_tree.html` | Eng yaxshi modelga taqlid qiluvchi daraxt | Tushuntirish · tekshiruv savollari 4 |
| 6 | `6_judge_app.html` | Qo‘llanma hukm: da’vo hukm ilovasi | Yakun · tekshiruv savollari 4 · qoʻllanma |

Bosh sahifa `index.html` · oʻqituvchi uchun javoblar `answers.html` (#a1 … #a6)

## Jild

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## Maʼlumot

- Bu **haqiqiy, ochiq o'quv ma'lumotlari** (Travel Insurance, 63,326 qator × 11 ustun). Manba: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Bu seriya **sun'iy maʼlumot yaratmaydi va maʼlumotni koʻpaytirmaydi (SMOTE va boshqalar yoʻq).** Nomutanosiblik (da'vo 1.46%) `class_weight='balanced'` va chegara orqali hal qilinadi.
- Ustunlar: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (bashorat qilinadigan)
- Qayta ishlash (2-bob, `code/common.py`dagi `clean()`): Gender boʻsh → Unknown · Duration ≤ 0 → 22 (mediana), > 731 → 731 · Age > 100 → 36 (mediana) · Net Sales eng yuqori/quyi 0.1% → −112 ~ 399.6 · Commission eng yuqori 0.1% → 186.71 · Destination eng yuqori 10 mamlakat + OTHER. Qatorlar oʻchirilmaydi.
- Boʻlinish: qatlamli 80:20, `random_state=42` → oʻquv 50,660 (da'vo 742) / sinov 12,666 (da'vo 185). Har bir qator raqami `data/split.csv`da qayd etilgan.
- Bazaviy chiziq (“hammasi da'vo yoʻq”): sinov aniqligi 98.54%, eslab qolish 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Ogohlantirish

Bu taʼlim uchun misol boʻlib, sugʻurta olish, sugʻurta haqi yoki tovon boʻyicha maslahat emas. Haqiqiy sugʻurta tekshiruvi va sugʻurta haqini hisoblash nazorat qoidalari va aktuar mezonlariga amal qiladi. Muayyan guruhga zarar yetkazuvchi xususiyatlardan (masalan, jins yoki yosh) foydalanish taqiqlanishi yoki cheklanishi mumkin.

---

<a id="ru"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (번역 예정)

---
<a id="ko"></a>
# AI (искусственный интеллект) x Бизнес #1 Страхование_01_модель_классификации

Это интерактивное пособие по созданию модели классификации, которая по 63 326 записям о страховании путешествий из центра выплат страховой компании заранее отбирает клиентов, готовых подать заявление на выплату. Можно следовать, нажимая кнопки, и запускать тот же код в Google Colab. В шести частях: обработка пропусков и выбросов → сравнение пяти моделей → порог и стоимость → дерево правил, перенесённое из лучшей модели в условия → приложение для принятия решений.

- Текст: Ahn Sangsun (генеральный директор M-Robo)
- Лицензия: CC BY-NC 4.0 (код, текст, рисунки). Данные соответствуют условиям первоисточника.
- Публичный адрес: https://adminmrobo.github.io/ai-biz-insurtech-01/ (имя репозитория выбрал автор)

## Язык

| Язык | Папка | Статус |
|---|---|---|
| 한국어 | `/` | Оригинал |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Перевод в процессе (добавим за один раз после вставки рисунков персонажей) |

Выбирается в верхнем правом углу страницы. Выбор запоминается в браузере (`it1_lang`), а также можно добавить `?lang=xx` к адресу. Для языка, которого ещё нет, выводится уведомление, и остаётся корейская версия.

## Список эпизодов

| Эпизод | Файлы | Название | Тип |
|---|---|---|---|
| 1 | `1_claim_question.html` | Заявок всего 1,5%: ловушка точности | Разбор · контрольных вопросов 4 |
| 2 | `2_data_cleaning.html` | Не удаляем, а исправляем: пропуски и выбросы | Метод · контрольных вопросов 3 |
| 3 | `3_five_models.html` | Пять моделей, пять границ | Анимация · контрольных вопросов 4 · регламент |
| 4 | `4_threshold_lab.html` | Лаборатория порогов и стоимости | Лаборатория · контрольных вопросов 3 · практических заданий 4 |
| 5 | `5_surrogate_tree.html` | Дерево, имитирующее лучшую модель | Разбор · контрольных вопросов 4 |
| 6 | `6_judge_app.html` | Справочник становится решением: приложение-судья | Итоги · контрольных вопросов 4 · регламент |

Главная страница `index.html` · эталон для преподавателя `answers.html` (#a1 … #a6)

## Папка

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## данные

- **Реальные открытые учебные данные** (Travel Insurance, 63 326 строк × 11 столбцов). Источник: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Эта серия **не создаёт синтетических данных и не увеличивает данные аугментацией (SMOTE и т.п.).** Дисбаланс (заявки 1,46%) решается через `class_weight='balanced'` и порог.
- Столбцы: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (цель предсказания)
- Обработка (эпизод 2, `clean()` в `code/common.py`): пропуск Gender → Unknown · Duration ≤ 0 → 22 (медиана), > 731 → 731 · Age > 100 → 36 (медиана) · Net Sales в верхних/нижних 0,1% → −112 ~ 399,6 · Commission в верхних 0,1% → 186,71 · Destination: 10 стран с наибольшим числом + OTHER. Строки не удаляются.
- Разбиение: стратифицированно 80:20, `random_state=42` → обучение 50 660 (заявок 742) / тест 12 666 (заявок 185). Номера строк записаны в `data/split.csv`.
- Базовая линия («никто не подаёт заявку»): точность на тесте 98,54%, полнота 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Внимание

Учебный пример; не является советом по страхованию, страховым взносам или выплатам. Реальные страховые решения и расчёт взносов следуют правилам регулятора и актуарным стандартам. Использование признаков, невыгодных отдельным группам (например, пола или возраста), может быть запрещено или ограничено.

---

<a id="vi"></a>

**[Tiếng Hàn](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (dự kiến dịch)

---
<a id="ko"></a>
# AI (Trí tuệ nhân tạo) x Kinh doanh #1 Insurtech_01_Mô hình phân loại

Đây là giáo trình tương tác xây dựng mô hình phân loại để dự đoán trước khách hàng sẽ yêu cầu bồi thường, dựa trên 63.326 hồ sơ đăng ký bảo hiểm du lịch tích lũy tại trung tâm bồi thường của công ty bảo hiểm. Chỉ cần bấm nút để làm theo, và có thể chạy nguyên mã đó trên Google Colab. Gồm sáu tập: xử lý giá trị thiếu và ngoại lai → so sánh năm mô hình → ngưỡng và chi phí → mô hình thay thế chuyển mô hình tốt nhất thành câu lệnh điều kiện → ứng dụng phán quyết.

- Viết bởi: Ahn Sangsun (Giám đốc điều hành M-Robo)
- Giấy phép: CC BY-NC 4.0 (mã, bài viết, hình). Dữ liệu tuân theo điều kiện của nguồn gốc.
- Địa chỉ công khai: https://adminmrobo.github.io/ai-biz-insurtech-01/ (tên kho lưu trữ do tác giả quyết định)

## Ngôn ngữ

| Ngôn ngữ | Thư mục | Trạng thái |
|---|---|---|
| 한국어 | `/` | Bản gốc |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Dự kiến dịch (sẽ dịch một lượt sau khi thêm hình nhân vật) |

Chọn ở hộp ngôn ngữ phía trên bên phải trang. Lựa chọn được ghi nhớ trong trình duyệt (`it1_lang`), cũng có thể thêm `?lang=xx` vào địa chỉ. Với bản ngôn ngữ chưa có, khi chọn chỉ hiện thông báo và vẫn ở bản tiếng Hàn.

## Danh sách tập

| Tập | Tệp | Tiêu đề | Loại |
|---|---|---|---|
| 1 | `1_claim_question.html` | Yêu cầu bồi thường chỉ 1,5%: cạm bẫy của độ chính xác | Dạng giải thích · 4 câu hỏi kiểm tra |
| 2 | `2_data_cleaning.html` | Đừng xóa, hãy sửa: giá trị thiếu và ngoại lai | Dạng phương pháp · 3 câu hỏi kiểm tra |
| 3 | `3_five_models.html` | Năm mô hình, năm ranh giới | Dạng hoạt hình · 4 câu hỏi kiểm tra · Hướng dẫn |
| 4 | `4_threshold_lab.html` | Phòng thí nghiệm ngưỡng và chi phí | Dạng phòng thí nghiệm · 3 câu hỏi kiểm tra · 4 bài thực hành |
| 5 | `5_surrogate_tree.html` | Cái cây bắt chước mô hình tốt nhất | Dạng giải thích · 4 câu hỏi kiểm tra |
| 6 | `6_judge_app.html` | Hướng dẫn chính là phán quyết: ứng dụng phán quyết bồi thường | Dạng tổng kết · 4 câu hỏi kiểm tra · Hướng dẫn |

Trang đầu `index.html` · Đáp án cho giảng viên `answers.html` (#a1 … #a6)

## Thư mục

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## Dữ liệu

- **Dữ liệu thực công khai dùng cho học tập** (Travel Insurance, 63.326 dòng × 11 cột). Nguồn gốc: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Loạt bài này **không tạo dữ liệu giả và không tăng cường dữ liệu (SMOTE v.v.).** Sự mất cân bằng (bồi thường 1,46%) được xử lý bằng `class_weight='balanced'` và ngưỡng.
- Cột: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (đối tượng dự đoán)
- Xử lý (tập 2, `clean()` trong `code/common.py`): Gender thiếu → Unknown · Duration ≤ 0 → 22 (trung vị), > 731 → 731 · Age > 100 → 36 (trung vị) · Net Sales top/bottom 0,1% → −112 ~ 399,6 · Commission top 0,1% → 186,71 · Destination top 10 nước + OTHER. Không xóa dòng nào.
- Chia dữ liệu: phân tầng 80:20, `random_state=42` → huấn luyện 50,660 (742 có yêu cầu bồi thường) / kiểm tra 12,666 (185 có yêu cầu bồi thường). Được ghi theo số dòng trong `data/split.csv`.
- Đường cơ sở ("tất cả không có yêu cầu bồi thường"): độ chính xác kiểm tra 98,54%, độ phủ 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Lưu ý

Đây là ví dụ phục vụ giáo dục, không phải tư vấn về việc mua bảo hiểm, phí bảo hiểm hay bồi thường. Thẩm định và định phí bảo hiểm thực tế tuân theo quy định giám sát và tiêu chuẩn tính toán bảo hiểm. Việc sử dụng các đặc điểm gây bất lợi cho một nhóm nào đó (ví dụ giới tính, tuổi) có thể bị cấm hoặc hạn chế.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[Korean](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (translation planned)

---
<a id="ko"></a>
# AI (Artificial Intelligence) x Business #1 Insurtech_01_Classification model

An interactive course that builds a classification model to identify, in advance, the customers likely to file an insurance claim, using 63,326 travel insurance records accumulated at an insurer's claims center. You follow along with button presses alone, and the same code runs as-is in Google Colab. It has six chapters: handling missing and outlying values → comparing five models → thresholds and costs → a surrogate model that moves the best model into conditional rules → a verdict app.

- Written by: Ahn Sangsun (CEO, M-Robo Inc.)
- License: CC BY-NC 4.0 (code, text, figures). The data follows the conditions of its original source.
- Public address: https://adminmrobo.github.io/ai-biz-insurtech-01/ (the repository name is chosen by the author)

## Language

| Language | Folder | Status |
|---|---|---|
| 한국어 | `/` | Original |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Translation planned (all at once after the character images are added) |

Choose from the language box at the top right of the page. The choice is remembered in the browser (`it1_lang`), and you can also add `?lang=xx` to the address. If you select a language version that does not exist yet, only a notice appears and you stay on the Korean version.

## Episode list

| Episode | Files | Title | Type |
|---|---|---|---|
| 1 | `1_claim_question.html` | Claims are only 1.5%: the trap of accuracy | Explanation type · 4 check questions |
| 2 | `2_data_cleaning.html` | Fix, don't delete: missing values and outliers | Method type · 3 check questions |
| 3 | `3_five_models.html` | Five models, five boundaries | Animation type · 4 check questions · guidelines |
| 4 | `4_threshold_lab.html` | Threshold & cost lab | Lab type · 3 check questions · 4 experiment tasks |
| 5 | `5_surrogate_tree.html` | The tree that imitates the best model | Explanation type · 4 check questions |
| 6 | `6_judge_app.html` | The rulebook is the judgment: claim judgment app | Summary type · 4 check questions · guidelines |

Home page `index.html` · instructor answers `answers.html` (#a1 … #a6)

## Folder

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## Data

- **Real, publicly available teaching data** (Travel Insurance, 63,326 rows × 11 columns). Source: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- This series **does not create synthetic data or augment the data (e.g., SMOTE).** The imbalance (1.46% claims) is handled with `class_weight='balanced'` and thresholds.
- Columns: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (the prediction target)
- Processing (Episode 2, `clean()` in `code/common.py`): Gender missing → Unknown · Duration ≤ 0 → 22 (median), > 731 → 731 · Age > 100 → 36 (median) · Net Sales top and bottom 0.1% → −112 to 399.6 · Commission top 0.1% → 186.71 · Destination top 10 countries + OTHER. No rows are deleted.
- Split: stratified 80:20, `random_state=42` → train 50,660 (742 claims) / test 12,666 (185 claims). Recorded per row number in `data/split.csv`.
- Baseline ("no claim for everyone"): test accuracy 98.54%, recall 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Caution

This is an educational example and not advice on buying insurance, insurance premiums, or claims. Actual insurance underwriting and premium setting follow supervisory regulations and actuarial standards. Using features that disadvantage specific groups (e.g., gender or age) may be prohibited or restricted.

---

<a id="en"></a>

**[Korean](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (translation planned)

---
<a id="ko"></a>
# AI (Artificial Intelligence) x Business #1 Insurtech_01_Classification model

An interactive course that builds a classification model to identify, in advance, the customers likely to file an insurance claim, using 63,326 travel insurance records accumulated at an insurer's claims center. You follow along with button presses alone, and the same code runs as-is in Google Colab. It has six chapters: handling missing and outlying values → comparing five models → thresholds and costs → a surrogate model that moves the best model into conditional rules → a verdict app.

- Written by: Ahn Sangsun (CEO, M-Robo Inc.)
- License: CC BY-NC 4.0 (code, text, figures). The data follows the conditions of its original source.
- Public address: https://adminmrobo.github.io/ai-biz-insurtech-01/ (the repository name is chosen by the author)

## Language

| Language | Folder | Status |
|---|---|---|
| 한국어 | `/` | Original |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Translation planned (all at once after the character images are added) |

Choose from the language box at the top right of the page. The choice is remembered in the browser (`it1_lang`), and you can also add `?lang=xx` to the address. If you select a language version that does not exist yet, only a notice appears and you stay on the Korean version.

## Episode list

| Episode | Files | Title | Type |
|---|---|---|---|
| 1 | `1_claim_question.html` | Claims are only 1.5%: the trap of accuracy | Explanation type · 4 check questions |
| 2 | `2_data_cleaning.html` | Fix, don't delete: missing values and outliers | Method type · 3 check questions |
| 3 | `3_five_models.html` | Five models, five boundaries | Animation type · 4 check questions · guidelines |
| 4 | `4_threshold_lab.html` | Threshold & cost lab | Lab type · 3 check questions · 4 experiment tasks |
| 5 | `5_surrogate_tree.html` | The tree that imitates the best model | Explanation type · 4 check questions |
| 6 | `6_judge_app.html` | The rulebook is the judgment: claim judgment app | Summary type · 4 check questions · guidelines |

Home page `index.html` · instructor answers `answers.html` (#a1 … #a6)

## Folder

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## Data

- **Real, publicly available teaching data** (Travel Insurance, 63,326 rows × 11 columns). Source: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- This series **does not create synthetic data or augment the data (e.g., SMOTE).** The imbalance (1.46% claims) is handled with `class_weight='balanced'` and thresholds.
- Columns: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (the prediction target)
- Processing (Episode 2, `clean()` in `code/common.py`): Gender missing → Unknown · Duration ≤ 0 → 22 (median), > 731 → 731 · Age > 100 → 36 (median) · Net Sales top and bottom 0.1% → −112 to 399.6 · Commission top 0.1% → 186.71 · Destination top 10 countries + OTHER. No rows are deleted.
- Split: stratified 80:20, `random_state=42` → train 50,660 (742 claims) / test 12,666 (185 claims). Recorded per row number in `data/split.csv`.
- Baseline ("no claim for everyone"): test accuracy 98.54%, recall 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Caution

This is an educational example and not advice on buying insurance, insurance premiums, or claims. Actual insurance underwriting and premium setting follow supervisory regulations and actuarial standards. Using features that disadvantage specific groups (e.g., gender or age) may be prohibited or restricted.

---

<a id="zh"></a>

**[Korean](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (translation planned)

---
<a id="ko"></a>
# AI（人工智能）x 商业 #1 保险科技_01_分类模型

这是一本交互式教材，用保险公司理赔中心积累的63,326条旅行保险投保记录，构建一个提前筛选出将会理赔的客户的分类模型。只需点按钮跟着做，同样的代码也能在 Google Colab 中原样运行。共六篇：缺失值·异常值处理 → 比较五个模型 → 阈值与成本 → 把最佳模型改写成条件语句的代理模型 → 判定应用。

- 撰文：撰文 · Ahn Sangsun（M-Robo 公司 CEO）
- 许可协议：CC BY-NC 4.0（代码、文字、图片）。数据遵循原始来源的条件。
- 公开地址：https://adminmrobo.github.io/ai-biz-insurtech-01/（仓库名由作者决定）

## 语言

| 语言 | 文件夹 | 状态 |
|---|---|---|
| 한국어 | `/` | 原文 |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | 翻译计划中（加入角色图片后一次完成） |

在页面右上角的语言框中选择。选择会记录在浏览器中（`it1_lang`），也可以在网址后加上 `?lang=xx`。选择尚未提供的语言版本时只会显示提示，并停留在韩文版。

## 集目录

| 集 | 文件 | 标题 | 类型 |
|---|---|---|---|
| 1 | `1_claim_question.html` | 索赔只占 1.5%：准确率的陷阱 | 讲解型 · 确认题 4 |
| 2 | `2_data_cleaning.html` | 不删，而是修正：缺失值与异常值 | 方法型 · 确认题 3 |
| 3 | `3_five_models.html` | 五个模型，五种边界 | 动画型 · 确认题 4 · 指南 |
| 4 | `4_threshold_lab.html` | 阈值与成本实验室 | 实验室型 · 确认题 3 · 实验作业 4 |
| 5 | `5_surrogate_tree.html` | 模仿最佳模型的决策树 | 讲解型 · 确认题 4 |
| 6 | `6_judge_app.html` | 标准即判定：索赔判定应用 | 总结型 · 确认题 4 · 指南 |

首页 `index.html` · 教育者答案 `answers.html`（#a1 … #a6）

## 文件夹

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## 数据

- 这是**真实的公开学习用数据**（Travel Insurance，63,326行 × 11列）。原始来源：https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- 本系列**不生成虚拟数据，也不做数据增强（如 SMOTE）**。不平衡（索赔 1.46%）通过 `class_weight='balanced'` 和阈值来处理。
- 列：Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim（预测目标）
- 处理（第 2 集，`code/common.py` 中的 `clean()`）：Gender 缺失 → Unknown · Duration ≤ 0 → 22（中位数），> 731 → 731 · Age > 100 → 36（中位数） · Net Sales 上下 0.1% → −112 ~ 399.6 · Commission 上 0.1% → 186.71 · Destination 取前 10 个国家 + OTHER。不删除任何行。
- 划分：分层 80:20，`random_state=42` → 学习 50,660（索赔 742）/ 测试 12,666（索赔 185）。按行号记录在 `data/split.csv` 中。
- 基准线（“全部回答无索赔”）：测试准确率 98.54%，召回率 0%。
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## 注意

这是教学用示例，不构成关于投保、保费或理赔的建议。实际的保险审核与保费计算遵循监管规定和精算标准。使用会对特定群体不利的特征（例如性别、年龄）可能被禁止或受到限制。

---

<a id="ja"></a>

**[Korean](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (translation planned)

---
<a id="ko"></a>
# AI（人工知能）× ビジネス #1 インシュアテック_01_分類モデル

保険会社の保険金センターに蓄積された旅行者保険の加入記録63,326件を使い、保険金を請求する顧客を事前に見分ける分類モデルを作るインタラクティブ教材です。ボタンを押すだけで追え、同じコードをGoogle Colabでそのまま実行できます。欠損値・外れ値の処理 → モデル五つの比較 → 閾値とコスト → 最良モデルを条件文に移す代理モデル → 判定アプリまで六話です。

- 文: 文 · Ahn Sangsun（株式会社M-Robo 代表）
- ライセンス: CC BY-NC 4.0（コード・文・図）。データは原出典の条件に従います。
- 公開アドレス: https://adminmrobo.github.io/ai-biz-insurtech-01/（リポジトリ名は作者が決めたもの）

## 言語

| 言語 | フォルダ | 状態 |
|---|---|---|
| 한국어 | `/` | 原本 |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | 翻訳予定（キャラクターの絵を入れた後にまとめて） |

ページ右上の言語ボックスで選びます。選択はブラウザに記憶され（`it1_lang`）、アドレスに `?lang=xx` を付けることもできます。まだない言語版を選ぶと案内が出て、韓国語版に留まります。

## 話の一覧

| 話 | ファイル | タイトル | 種類 |
|---|---|---|---|
| 1 | `1_claim_question.html` | 請求は1.5%：正解率の罠 | 解説型 · 確認問題4 |
| 2 | `2_data_cleaning.html` | 消さずに直す：欠損値と外れ値 | 方法型 · 確認問題3 |
| 3 | `3_five_models.html` | モデル五つ、境界五つ | アニメーション型 · 確認問題4 · ガイドライン |
| 4 | `4_threshold_lab.html` | 閾値とコストの実験室 | 実験室型 · 確認問題3 · 実験課題4 |
| 5 | `5_surrogate_tree.html` | 最良モデルをまねる木 | 解説型 · 確認問題4 |
| 6 | `6_judge_app.html` | 基準書がそのまま判定：請求判定アプリ | まとめ型 · 確認問題4 · ガイドライン |

トップ画面 `index.html` · 教育者用の正解 `answers.html`（#a1 … #a6）

## フォルダ

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## データ

- **実際に公開されている学習用データ**です（Travel Insurance、63,326行 × 11列）。原本: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- このシリーズは**仮想データを作ったり、データを水増し（SMOTEなど）したりはしません。** 不均衡（請求1.46%）は `class_weight='balanced'` と閾値で扱います。
- 列: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim（当てる対象）
- 処理（2話、`code/common.py` の `clean()`）: Gender欠損 → Unknown · Duration ≤ 0 → 22（中央値）、> 731 → 731 · Age > 100 → 36（中央値） · Net Sales 上下位0.1% → −112 〜 399.6 · Commission 上位0.1% → 186.71 · Destination 上位10か国 + OTHER。行は削除しません。
- 分け方: 層化80:20、`random_state=42` → 学習 50,660（請求742）/ 試験 12,666（請求185）。`data/split.csv` に行番号ごとに記録。
- 基準線（「すべて請求なし」）: 試験の正解率98.54%、再現率0%。
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## 注意

教育用の例であり、保険加入・保険料・保険金についての助言ではありません。実際の保険審査と保険料算定は監督規定と数理基準に従います。特定の集団に不利な特徴（例：性別・年齢）の利用は、禁止または制限される場合があります。

---

<a id="uz"></a>

**[Koreyscha](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (tarjima kutilmoqda)

---
<a id="ko"></a>
# AI(sun'iy intellekt) x Biznes #1 Insurtech_01_tasnif modeli

Sug'urta kompaniyasining zarar boshqarmasida to'plangan 63,326 ta sayohat sug'urtasi yozuvi asosida, sug'urta puli da'vo qiladigan mijozlarni oldindan ajratadigan tasniflash modelini yaratadigan interaktiv qo'llanma. Tugmalar bosib kuzatasiz, xuddi shu kodni Google Colab'da to'g'ridan-to'g'ri ishga tushirishingiz mumkin. Yetishmayotgan qiymatlar va chetga chiqqan qiymatlarni hal qilish → beshta modelni solishtirish → chegara va xarajat → eng yaxshi modelni shartli operatorlarga o'tkazadigan vakil model → hukm ilovasi — jami olti qism.

- Matn: Ahn Sangsun (M-Robo kompaniyasi rahbari)
- Litsenziya: CC BY-NC 4.0 (kod, matn, rasmlar). Maʼlumot asl manba shartlariga boʻysunadi.
- Ochiq manzil: https://adminmrobo.github.io/ai-biz-insurtech-01/ (omborning nomini muallif belgilagan)

## Til

| Til | Jild | Holat |
|---|---|---|
| 한국어 | `/` | Asl |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Tarjima kutilmoqda (xarakter rasmlari qoʻyilgach, bir vaqtda) |

Sahifaning oʻng yuqorisidagi til qutisidan tanlang. Tanlov brauzerda saqlanadi (`it1_lang`), manzilga `?lang=xx` qoʻshsa ham boʻladi. Hali tayyor boʻlmagan til tanlansa, faqat xabar chiqadi va koreyscha versiyada qolinadi.

## Boblar roʻyxati

| Bob | Fayllar | Sarlavha | Turi |
|---|---|---|---|
| 1 | `1_claim_question.html` | Da'vo 1.5%: aniqlik tuzogʻi | Tushuntirish · tekshiruv savollari 4 |
| 2 | `2_data_cleaning.html` | Oʻchirmang, tuzating: boʻsh qiymatlar va chetga chiquvchilar | Usul · tekshiruv savollari 3 |
| 3 | `3_five_models.html` | Besh model, besh chegara | Animatsiya · tekshiruv savollari 4 · qoʻllanma |
| 4 | `4_threshold_lab.html` | Chegara va xarajat laboratoriyasi | Laboratoriya · tekshiruv savollari 3 · tajriba vazifalari 4 |
| 5 | `5_surrogate_tree.html` | Eng yaxshi modelga taqlid qiluvchi daraxt | Tushuntirish · tekshiruv savollari 4 |
| 6 | `6_judge_app.html` | Qo‘llanma hukm: da’vo hukm ilovasi | Yakun · tekshiruv savollari 4 · qoʻllanma |

Bosh sahifa `index.html` · oʻqituvchi uchun javoblar `answers.html` (#a1 … #a6)

## Jild

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## Maʼlumot

- Bu **haqiqiy, ochiq o'quv ma'lumotlari** (Travel Insurance, 63,326 qator × 11 ustun). Manba: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Bu seriya **sun'iy maʼlumot yaratmaydi va maʼlumotni koʻpaytirmaydi (SMOTE va boshqalar yoʻq).** Nomutanosiblik (da'vo 1.46%) `class_weight='balanced'` va chegara orqali hal qilinadi.
- Ustunlar: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (bashorat qilinadigan)
- Qayta ishlash (2-bob, `code/common.py`dagi `clean()`): Gender boʻsh → Unknown · Duration ≤ 0 → 22 (mediana), > 731 → 731 · Age > 100 → 36 (mediana) · Net Sales eng yuqori/quyi 0.1% → −112 ~ 399.6 · Commission eng yuqori 0.1% → 186.71 · Destination eng yuqori 10 mamlakat + OTHER. Qatorlar oʻchirilmaydi.
- Boʻlinish: qatlamli 80:20, `random_state=42` → oʻquv 50,660 (da'vo 742) / sinov 12,666 (da'vo 185). Har bir qator raqami `data/split.csv`da qayd etilgan.
- Bazaviy chiziq (“hammasi da'vo yoʻq”): sinov aniqligi 98.54%, eslab qolish 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Ogohlantirish

Bu taʼlim uchun misol boʻlib, sugʻurta olish, sugʻurta haqi yoki tovon boʻyicha maslahat emas. Haqiqiy sugʻurta tekshiruvi va sugʻurta haqini hisoblash nazorat qoidalari va aktuar mezonlariga amal qiladi. Muayyan guruhga zarar yetkazuvchi xususiyatlardan (masalan, jins yoki yosh) foydalanish taqiqlanishi yoki cheklanishi mumkin.

---

<a id="ru"></a>

**[Korean](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (translation planned)

---
<a id="ko"></a>
# AI (искусственный интеллект) x Бизнес #1 Страхование_01_модель_классификации

Это интерактивное пособие по созданию модели классификации, которая по 63 326 записям о страховании путешествий из центра выплат страховой компании заранее отбирает клиентов, готовых подать заявление на выплату. Можно следовать, нажимая кнопки, и запускать тот же код в Google Colab. В шести частях: обработка пропусков и выбросов → сравнение пяти моделей → порог и стоимость → дерево правил, перенесённое из лучшей модели в условия → приложение для принятия решений.

- Текст: Ahn Sangsun (генеральный директор M-Robo)
- Лицензия: CC BY-NC 4.0 (код, текст, рисунки). Данные соответствуют условиям первоисточника.
- Публичный адрес: https://adminmrobo.github.io/ai-biz-insurtech-01/ (имя репозитория выбрал автор)

## Язык

| Язык | Папка | Статус |
|---|---|---|
| 한국어 | `/` | Оригинал |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Перевод в процессе (добавим за один раз после вставки рисунков персонажей) |

Выбирается в верхнем правом углу страницы. Выбор запоминается в браузере (`it1_lang`), а также можно добавить `?lang=xx` к адресу. Для языка, которого ещё нет, выводится уведомление, и остаётся корейская версия.

## Список эпизодов

| Эпизод | Файлы | Название | Тип |
|---|---|---|---|
| 1 | `1_claim_question.html` | Заявок всего 1,5%: ловушка точности | Разбор · контрольных вопросов 4 |
| 2 | `2_data_cleaning.html` | Не удаляем, а исправляем: пропуски и выбросы | Метод · контрольных вопросов 3 |
| 3 | `3_five_models.html` | Пять моделей, пять границ | Анимация · контрольных вопросов 4 · регламент |
| 4 | `4_threshold_lab.html` | Лаборатория порогов и стоимости | Лаборатория · контрольных вопросов 3 · практических заданий 4 |
| 5 | `5_surrogate_tree.html` | Дерево, имитирующее лучшую модель | Разбор · контрольных вопросов 4 |
| 6 | `6_judge_app.html` | Справочник становится решением: приложение-судья | Итоги · контрольных вопросов 4 · регламент |

Главная страница `index.html` · эталон для преподавателя `answers.html` (#a1 … #a6)

## Папка

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## данные

- **Реальные открытые учебные данные** (Travel Insurance, 63 326 строк × 11 столбцов). Источник: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Эта серия **не создаёт синтетических данных и не увеличивает данные аугментацией (SMOTE и т.п.).** Дисбаланс (заявки 1,46%) решается через `class_weight='balanced'` и порог.
- Столбцы: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (цель предсказания)
- Обработка (эпизод 2, `clean()` в `code/common.py`): пропуск Gender → Unknown · Duration ≤ 0 → 22 (медиана), > 731 → 731 · Age > 100 → 36 (медиана) · Net Sales в верхних/нижних 0,1% → −112 ~ 399,6 · Commission в верхних 0,1% → 186,71 · Destination: 10 стран с наибольшим числом + OTHER. Строки не удаляются.
- Разбиение: стратифицированно 80:20, `random_state=42` → обучение 50 660 (заявок 742) / тест 12 666 (заявок 185). Номера строк записаны в `data/split.csv`.
- Базовая линия («никто не подаёт заявку»): точность на тесте 98,54%, полнота 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Внимание

Учебный пример; не является советом по страхованию, страховым взносам или выплатам. Реальные страховые решения и расчёт взносов следуют правилам регулятора и актуарным стандартам. Использование признаков, невыгодных отдельным группам (например, пола или возраста), может быть запрещено или ограничено.

---

<a id="vi"></a>

**[Tiếng Hàn](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (dự kiến dịch)

---
<a id="ko"></a>
# AI (Trí tuệ nhân tạo) x Kinh doanh #1 Insurtech_01_Mô hình phân loại

Đây là giáo trình tương tác xây dựng mô hình phân loại để dự đoán trước khách hàng sẽ yêu cầu bồi thường, dựa trên 63.326 hồ sơ đăng ký bảo hiểm du lịch tích lũy tại trung tâm bồi thường của công ty bảo hiểm. Chỉ cần bấm nút để làm theo, và có thể chạy nguyên mã đó trên Google Colab. Gồm sáu tập: xử lý giá trị thiếu và ngoại lai → so sánh năm mô hình → ngưỡng và chi phí → mô hình thay thế chuyển mô hình tốt nhất thành câu lệnh điều kiện → ứng dụng phán quyết.

- Viết bởi: Ahn Sangsun (Giám đốc điều hành M-Robo)
- Giấy phép: CC BY-NC 4.0 (mã, bài viết, hình). Dữ liệu tuân theo điều kiện của nguồn gốc.
- Địa chỉ công khai: https://adminmrobo.github.io/ai-biz-insurtech-01/ (tên kho lưu trữ do tác giả quyết định)

## Ngôn ngữ

| Ngôn ngữ | Thư mục | Trạng thái |
|---|---|---|
| 한국어 | `/` | Bản gốc |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Dự kiến dịch (sẽ dịch một lượt sau khi thêm hình nhân vật) |

Chọn ở hộp ngôn ngữ phía trên bên phải trang. Lựa chọn được ghi nhớ trong trình duyệt (`it1_lang`), cũng có thể thêm `?lang=xx` vào địa chỉ. Với bản ngôn ngữ chưa có, khi chọn chỉ hiện thông báo và vẫn ở bản tiếng Hàn.

## Danh sách tập

| Tập | Tệp | Tiêu đề | Loại |
|---|---|---|---|
| 1 | `1_claim_question.html` | Yêu cầu bồi thường chỉ 1,5%: cạm bẫy của độ chính xác | Dạng giải thích · 4 câu hỏi kiểm tra |
| 2 | `2_data_cleaning.html` | Đừng xóa, hãy sửa: giá trị thiếu và ngoại lai | Dạng phương pháp · 3 câu hỏi kiểm tra |
| 3 | `3_five_models.html` | Năm mô hình, năm ranh giới | Dạng hoạt hình · 4 câu hỏi kiểm tra · Hướng dẫn |
| 4 | `4_threshold_lab.html` | Phòng thí nghiệm ngưỡng và chi phí | Dạng phòng thí nghiệm · 3 câu hỏi kiểm tra · 4 bài thực hành |
| 5 | `5_surrogate_tree.html` | Cái cây bắt chước mô hình tốt nhất | Dạng giải thích · 4 câu hỏi kiểm tra |
| 6 | `6_judge_app.html` | Hướng dẫn chính là phán quyết: ứng dụng phán quyết bồi thường | Dạng tổng kết · 4 câu hỏi kiểm tra · Hướng dẫn |

Trang đầu `index.html` · Đáp án cho giảng viên `answers.html` (#a1 … #a6)

## Thư mục

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## Dữ liệu

- **Dữ liệu thực công khai dùng cho học tập** (Travel Insurance, 63.326 dòng × 11 cột). Nguồn gốc: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Loạt bài này **không tạo dữ liệu giả và không tăng cường dữ liệu (SMOTE v.v.).** Sự mất cân bằng (bồi thường 1,46%) được xử lý bằng `class_weight='balanced'` và ngưỡng.
- Cột: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (đối tượng dự đoán)
- Xử lý (tập 2, `clean()` trong `code/common.py`): Gender thiếu → Unknown · Duration ≤ 0 → 22 (trung vị), > 731 → 731 · Age > 100 → 36 (trung vị) · Net Sales top/bottom 0,1% → −112 ~ 399,6 · Commission top 0,1% → 186,71 · Destination top 10 nước + OTHER. Không xóa dòng nào.
- Chia dữ liệu: phân tầng 80:20, `random_state=42` → huấn luyện 50,660 (742 có yêu cầu bồi thường) / kiểm tra 12,666 (185 có yêu cầu bồi thường). Được ghi theo số dòng trong `data/split.csv`.
- Đường cơ sở ("tất cả không có yêu cầu bồi thường"): độ chính xác kiểm tra 98,54%, độ phủ 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Lưu ý

Đây là ví dụ phục vụ giáo dục, không phải tư vấn về việc mua bảo hiểm, phí bảo hiểm hay bồi thường. Thẩm định và định phí bảo hiểm thực tế tuân theo quy định giám sát và tiêu chuẩn tính toán bảo hiểm. Việc sử dụng các đặc điểm gây bất lợi cho một nhóm nào đó (ví dụ giới tính, tuổi) có thể bị cấm hoặc hạn chế.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский（翻译待定）

---
<a id="ko"></a>
# AI（人工智能）x 商业 #1 保险科技_01_分类模型

这是一本交互式教材，用保险公司理赔中心积累的63,326条旅行保险投保记录，构建一个提前筛选出将会理赔的客户的分类模型。只需点按钮跟着做，同样的代码也能在 Google Colab 中原样运行。共六篇：缺失值·异常值处理 → 比较五个模型 → 阈值与成本 → 把最佳模型改写成条件语句的代理模型 → 判定应用。

- 撰文：撰文 · Ahn Sangsun（M-Robo 公司 CEO）
- 许可协议：CC BY-NC 4.0（代码、文字、图片）。数据遵循原始来源的条件。
- 公开地址：https://adminmrobo.github.io/ai-biz-insurtech-01/（仓库名由作者决定）

## 语言

| 语言 | 文件夹 | 状态 |
|---|---|---|
| 한국어 | `/` | 原文 |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | 翻译计划中（加入角色图片后一次完成） |

在页面右上角的语言框中选择。选择会记录在浏览器中（`it1_lang`），也可以在网址后加上 `?lang=xx`。选择尚未提供的语言版本时只会显示提示，并停留在韩文版。

## 集目录

| 集 | 文件 | 标题 | 类型 |
|---|---|---|---|
| 1 | `1_claim_question.html` | 索赔只占 1.5%：准确率的陷阱 | 讲解型 · 确认题 4 |
| 2 | `2_data_cleaning.html` | 不删，而是修正：缺失值与异常值 | 方法型 · 确认题 3 |
| 3 | `3_five_models.html` | 五个模型，五种边界 | 动画型 · 确认题 4 · 指南 |
| 4 | `4_threshold_lab.html` | 阈值与成本实验室 | 实验室型 · 确认题 3 · 实验作业 4 |
| 5 | `5_surrogate_tree.html` | 模仿最佳模型的决策树 | 讲解型 · 确认题 4 |
| 6 | `6_judge_app.html` | 标准即判定：索赔判定应用 | 总结型 · 确认题 4 · 指南 |

首页 `index.html` · 教育者答案 `answers.html`（#a1 … #a6）

## 文件夹

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## 数据

- 这是**真实的公开学习用数据**（Travel Insurance，63,326行 × 11列）。原始来源：https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- 本系列**不生成虚拟数据，也不做数据增强（如 SMOTE）**。不平衡（索赔 1.46%）通过 `class_weight='balanced'` 和阈值来处理。
- 列：Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim（预测目标）
- 处理（第 2 集，`code/common.py` 中的 `clean()`）：Gender 缺失 → Unknown · Duration ≤ 0 → 22（中位数），> 731 → 731 · Age > 100 → 36（中位数） · Net Sales 上下 0.1% → −112 ~ 399.6 · Commission 上 0.1% → 186.71 · Destination 取前 10 个国家 + OTHER。不删除任何行。
- 划分：分层 80:20，`random_state=42` → 学习 50,660（索赔 742）/ 测试 12,666（索赔 185）。按行号记录在 `data/split.csv` 中。
- 基准线（“全部回答无索赔”）：测试准确率 98.54%，召回率 0%。
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## 注意

这是教学用示例，不构成关于投保、保费或理赔的建议。实际的保险审核与保费计算遵循监管规定和精算标准。使用会对特定群体不利的特征（例如性别、年龄）可能被禁止或受到限制。

---

<a id="en"></a>

**[Korean](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (translation planned)

---
<a id="ko"></a>
# AI (Artificial Intelligence) x Business #1 Insurtech_01_Classification model

An interactive course that builds a classification model to identify, in advance, the customers likely to file an insurance claim, using 63,326 travel insurance records accumulated at an insurer's claims center. You follow along with button presses alone, and the same code runs as-is in Google Colab. It has six chapters: handling missing and outlying values → comparing five models → thresholds and costs → a surrogate model that moves the best model into conditional rules → a verdict app.

- Written by: Ahn Sangsun (CEO, M-Robo Inc.)
- License: CC BY-NC 4.0 (code, text, figures). The data follows the conditions of its original source.
- Public address: https://adminmrobo.github.io/ai-biz-insurtech-01/ (the repository name is chosen by the author)

## Language

| Language | Folder | Status |
|---|---|---|
| 한국어 | `/` | Original |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Translation planned (all at once after the character images are added) |

Choose from the language box at the top right of the page. The choice is remembered in the browser (`it1_lang`), and you can also add `?lang=xx` to the address. If you select a language version that does not exist yet, only a notice appears and you stay on the Korean version.

## Episode list

| Episode | Files | Title | Type |
|---|---|---|---|
| 1 | `1_claim_question.html` | Claims are only 1.5%: the trap of accuracy | Explanation type · 4 check questions |
| 2 | `2_data_cleaning.html` | Fix, don't delete: missing values and outliers | Method type · 3 check questions |
| 3 | `3_five_models.html` | Five models, five boundaries | Animation type · 4 check questions · guidelines |
| 4 | `4_threshold_lab.html` | Threshold & cost lab | Lab type · 3 check questions · 4 experiment tasks |
| 5 | `5_surrogate_tree.html` | The tree that imitates the best model | Explanation type · 4 check questions |
| 6 | `6_judge_app.html` | The rulebook is the judgment: claim judgment app | Summary type · 4 check questions · guidelines |

Home page `index.html` · instructor answers `answers.html` (#a1 … #a6)

## Folder

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## Data

- **Real, publicly available teaching data** (Travel Insurance, 63,326 rows × 11 columns). Source: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- This series **does not create synthetic data or augment the data (e.g., SMOTE).** The imbalance (1.46% claims) is handled with `class_weight='balanced'` and thresholds.
- Columns: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (the prediction target)
- Processing (Episode 2, `clean()` in `code/common.py`): Gender missing → Unknown · Duration ≤ 0 → 22 (median), > 731 → 731 · Age > 100 → 36 (median) · Net Sales top and bottom 0.1% → −112 to 399.6 · Commission top 0.1% → 186.71 · Destination top 10 countries + OTHER. No rows are deleted.
- Split: stratified 80:20, `random_state=42` → train 50,660 (742 claims) / test 12,666 (185 claims). Recorded per row number in `data/split.csv`.
- Baseline ("no claim for everyone"): test accuracy 98.54%, recall 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Caution

This is an educational example and not advice on buying insurance, insurance premiums, or claims. Actual insurance underwriting and premium setting follow supervisory regulations and actuarial standards. Using features that disadvantage specific groups (e.g., gender or age) may be prohibited or restricted.

---

<a id="zh"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский（翻译待定）

---
<a id="ko"></a>
# AI（人工智能）x 商业 #1 保险科技_01_分类模型

这是一本交互式教材，用保险公司理赔中心积累的63,326条旅行保险投保记录，构建一个提前筛选出将会理赔的客户的分类模型。只需点按钮跟着做，同样的代码也能在 Google Colab 中原样运行。共六篇：缺失值·异常值处理 → 比较五个模型 → 阈值与成本 → 把最佳模型改写成条件语句的代理模型 → 判定应用。

- 撰文：撰文 · Ahn Sangsun（M-Robo 公司 CEO）
- 许可协议：CC BY-NC 4.0（代码、文字、图片）。数据遵循原始来源的条件。
- 公开地址：https://adminmrobo.github.io/ai-biz-insurtech-01/（仓库名由作者决定）

## 语言

| 语言 | 文件夹 | 状态 |
|---|---|---|
| 한국어 | `/` | 原文 |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | 翻译计划中（加入角色图片后一次完成） |

在页面右上角的语言框中选择。选择会记录在浏览器中（`it1_lang`），也可以在网址后加上 `?lang=xx`。选择尚未提供的语言版本时只会显示提示，并停留在韩文版。

## 集目录

| 集 | 文件 | 标题 | 类型 |
|---|---|---|---|
| 1 | `1_claim_question.html` | 索赔只占 1.5%：准确率的陷阱 | 讲解型 · 确认题 4 |
| 2 | `2_data_cleaning.html` | 不删，而是修正：缺失值与异常值 | 方法型 · 确认题 3 |
| 3 | `3_five_models.html` | 五个模型，五种边界 | 动画型 · 确认题 4 · 指南 |
| 4 | `4_threshold_lab.html` | 阈值与成本实验室 | 实验室型 · 确认题 3 · 实验作业 4 |
| 5 | `5_surrogate_tree.html` | 模仿最佳模型的决策树 | 讲解型 · 确认题 4 |
| 6 | `6_judge_app.html` | 标准即判定：索赔判定应用 | 总结型 · 确认题 4 · 指南 |

首页 `index.html` · 教育者答案 `answers.html`（#a1 … #a6）

## 文件夹

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## 数据

- 这是**真实的公开学习用数据**（Travel Insurance，63,326行 × 11列）。原始来源：https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- 本系列**不生成虚拟数据，也不做数据增强（如 SMOTE）**。不平衡（索赔 1.46%）通过 `class_weight='balanced'` 和阈值来处理。
- 列：Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim（预测目标）
- 处理（第 2 集，`code/common.py` 中的 `clean()`）：Gender 缺失 → Unknown · Duration ≤ 0 → 22（中位数），> 731 → 731 · Age > 100 → 36（中位数） · Net Sales 上下 0.1% → −112 ~ 399.6 · Commission 上 0.1% → 186.71 · Destination 取前 10 个国家 + OTHER。不删除任何行。
- 划分：分层 80:20，`random_state=42` → 学习 50,660（索赔 742）/ 测试 12,666（索赔 185）。按行号记录在 `data/split.csv` 中。
- 基准线（“全部回答无索赔”）：测试准确率 98.54%，召回率 0%。
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## 注意

这是教学用示例，不构成关于投保、保费或理赔的建议。实际的保险审核与保费计算遵循监管规定和精算标准。使用会对特定群体不利的特征（例如性别、年龄）可能被禁止或受到限制。

---

<a id="ja"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский（翻译待定）

---
<a id="ko"></a>
# AI（人工知能）× ビジネス #1 インシュアテック_01_分類モデル

保険会社の保険金センターに蓄積された旅行者保険の加入記録63,326件を使い、保険金を請求する顧客を事前に見分ける分類モデルを作るインタラクティブ教材です。ボタンを押すだけで追え、同じコードをGoogle Colabでそのまま実行できます。欠損値・外れ値の処理 → モデル五つの比較 → 閾値とコスト → 最良モデルを条件文に移す代理モデル → 判定アプリまで六話です。

- 文: 文 · Ahn Sangsun（株式会社M-Robo 代表）
- ライセンス: CC BY-NC 4.0（コード・文・図）。データは原出典の条件に従います。
- 公開アドレス: https://adminmrobo.github.io/ai-biz-insurtech-01/（リポジトリ名は作者が決めたもの）

## 言語

| 言語 | フォルダ | 状態 |
|---|---|---|
| 한국어 | `/` | 原本 |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | 翻訳予定（キャラクターの絵を入れた後にまとめて） |

ページ右上の言語ボックスで選びます。選択はブラウザに記憶され（`it1_lang`）、アドレスに `?lang=xx` を付けることもできます。まだない言語版を選ぶと案内が出て、韓国語版に留まります。

## 話の一覧

| 話 | ファイル | タイトル | 種類 |
|---|---|---|---|
| 1 | `1_claim_question.html` | 請求は1.5%：正解率の罠 | 解説型 · 確認問題4 |
| 2 | `2_data_cleaning.html` | 消さずに直す：欠損値と外れ値 | 方法型 · 確認問題3 |
| 3 | `3_five_models.html` | モデル五つ、境界五つ | アニメーション型 · 確認問題4 · ガイドライン |
| 4 | `4_threshold_lab.html` | 閾値とコストの実験室 | 実験室型 · 確認問題3 · 実験課題4 |
| 5 | `5_surrogate_tree.html` | 最良モデルをまねる木 | 解説型 · 確認問題4 |
| 6 | `6_judge_app.html` | 基準書がそのまま判定：請求判定アプリ | まとめ型 · 確認問題4 · ガイドライン |

トップ画面 `index.html` · 教育者用の正解 `answers.html`（#a1 … #a6）

## フォルダ

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## データ

- **実際に公開されている学習用データ**です（Travel Insurance、63,326行 × 11列）。原本: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- このシリーズは**仮想データを作ったり、データを水増し（SMOTEなど）したりはしません。** 不均衡（請求1.46%）は `class_weight='balanced'` と閾値で扱います。
- 列: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim（当てる対象）
- 処理（2話、`code/common.py` の `clean()`）: Gender欠損 → Unknown · Duration ≤ 0 → 22（中央値）、> 731 → 731 · Age > 100 → 36（中央値） · Net Sales 上下位0.1% → −112 〜 399.6 · Commission 上位0.1% → 186.71 · Destination 上位10か国 + OTHER。行は削除しません。
- 分け方: 層化80:20、`random_state=42` → 学習 50,660（請求742）/ 試験 12,666（請求185）。`data/split.csv` に行番号ごとに記録。
- 基準線（「すべて請求なし」）: 試験の正解率98.54%、再現率0%。
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## 注意

教育用の例であり、保険加入・保険料・保険金についての助言ではありません。実際の保険審査と保険料算定は監督規定と数理基準に従います。特定の集団に不利な特徴（例：性別・年齢）の利用は、禁止または制限される場合があります。

---

<a id="uz"></a>

**[Koreyscha](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (tarjima kutilmoqda)

---
<a id="ko"></a>
# AI(sun'iy intellekt) x Biznes #1 Insurtech_01_tasnif modeli

Sug'urta kompaniyasining zarar boshqarmasida to'plangan 63,326 ta sayohat sug'urtasi yozuvi asosida, sug'urta puli da'vo qiladigan mijozlarni oldindan ajratadigan tasniflash modelini yaratadigan interaktiv qo'llanma. Tugmalar bosib kuzatasiz, xuddi shu kodni Google Colab'da to'g'ridan-to'g'ri ishga tushirishingiz mumkin. Yetishmayotgan qiymatlar va chetga chiqqan qiymatlarni hal qilish → beshta modelni solishtirish → chegara va xarajat → eng yaxshi modelni shartli operatorlarga o'tkazadigan vakil model → hukm ilovasi — jami olti qism.

- Matn: Ahn Sangsun (M-Robo kompaniyasi rahbari)
- Litsenziya: CC BY-NC 4.0 (kod, matn, rasmlar). Maʼlumot asl manba shartlariga boʻysunadi.
- Ochiq manzil: https://adminmrobo.github.io/ai-biz-insurtech-01/ (omborning nomini muallif belgilagan)

## Til

| Til | Jild | Holat |
|---|---|---|
| 한국어 | `/` | Asl |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Tarjima kutilmoqda (xarakter rasmlari qoʻyilgach, bir vaqtda) |

Sahifaning oʻng yuqorisidagi til qutisidan tanlang. Tanlov brauzerda saqlanadi (`it1_lang`), manzilga `?lang=xx` qoʻshsa ham boʻladi. Hali tayyor boʻlmagan til tanlansa, faqat xabar chiqadi va koreyscha versiyada qolinadi.

## Boblar roʻyxati

| Bob | Fayllar | Sarlavha | Turi |
|---|---|---|---|
| 1 | `1_claim_question.html` | Da'vo 1.5%: aniqlik tuzogʻi | Tushuntirish · tekshiruv savollari 4 |
| 2 | `2_data_cleaning.html` | Oʻchirmang, tuzating: boʻsh qiymatlar va chetga chiquvchilar | Usul · tekshiruv savollari 3 |
| 3 | `3_five_models.html` | Besh model, besh chegara | Animatsiya · tekshiruv savollari 4 · qoʻllanma |
| 4 | `4_threshold_lab.html` | Chegara va xarajat laboratoriyasi | Laboratoriya · tekshiruv savollari 3 · tajriba vazifalari 4 |
| 5 | `5_surrogate_tree.html` | Eng yaxshi modelga taqlid qiluvchi daraxt | Tushuntirish · tekshiruv savollari 4 |
| 6 | `6_judge_app.html` | Qo‘llanma hukm: da’vo hukm ilovasi | Yakun · tekshiruv savollari 4 · qoʻllanma |

Bosh sahifa `index.html` · oʻqituvchi uchun javoblar `answers.html` (#a1 … #a6)

## Jild

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## Maʼlumot

- Bu **haqiqiy, ochiq o'quv ma'lumotlari** (Travel Insurance, 63,326 qator × 11 ustun). Manba: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Bu seriya **sun'iy maʼlumot yaratmaydi va maʼlumotni koʻpaytirmaydi (SMOTE va boshqalar yoʻq).** Nomutanosiblik (da'vo 1.46%) `class_weight='balanced'` va chegara orqali hal qilinadi.
- Ustunlar: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (bashorat qilinadigan)
- Qayta ishlash (2-bob, `code/common.py`dagi `clean()`): Gender boʻsh → Unknown · Duration ≤ 0 → 22 (mediana), > 731 → 731 · Age > 100 → 36 (mediana) · Net Sales eng yuqori/quyi 0.1% → −112 ~ 399.6 · Commission eng yuqori 0.1% → 186.71 · Destination eng yuqori 10 mamlakat + OTHER. Qatorlar oʻchirilmaydi.
- Boʻlinish: qatlamli 80:20, `random_state=42` → oʻquv 50,660 (da'vo 742) / sinov 12,666 (da'vo 185). Har bir qator raqami `data/split.csv`da qayd etilgan.
- Bazaviy chiziq (“hammasi da'vo yoʻq”): sinov aniqligi 98.54%, eslab qolish 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Ogohlantirish

Bu taʼlim uchun misol boʻlib, sugʻurta olish, sugʻurta haqi yoki tovon boʻyicha maslahat emas. Haqiqiy sugʻurta tekshiruvi va sugʻurta haqini hisoblash nazorat qoidalari va aktuar mezonlariga amal qiladi. Muayyan guruhga zarar yetkazuvchi xususiyatlardan (masalan, jins yoki yosh) foydalanish taqiqlanishi yoki cheklanishi mumkin.

---

<a id="ru"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский（翻译待定）

---
<a id="ko"></a>
# AI (искусственный интеллект) x Бизнес #1 Страхование_01_модель_классификации

Это интерактивное пособие по созданию модели классификации, которая по 63 326 записям о страховании путешествий из центра выплат страховой компании заранее отбирает клиентов, готовых подать заявление на выплату. Можно следовать, нажимая кнопки, и запускать тот же код в Google Colab. В шести частях: обработка пропусков и выбросов → сравнение пяти моделей → порог и стоимость → дерево правил, перенесённое из лучшей модели в условия → приложение для принятия решений.

- Текст: Ahn Sangsun (генеральный директор M-Robo)
- Лицензия: CC BY-NC 4.0 (код, текст, рисунки). Данные соответствуют условиям первоисточника.
- Публичный адрес: https://adminmrobo.github.io/ai-biz-insurtech-01/ (имя репозитория выбрал автор)

## Язык

| Язык | Папка | Статус |
|---|---|---|
| 한국어 | `/` | Оригинал |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Перевод в процессе (добавим за один раз после вставки рисунков персонажей) |

Выбирается в верхнем правом углу страницы. Выбор запоминается в браузере (`it1_lang`), а также можно добавить `?lang=xx` к адресу. Для языка, которого ещё нет, выводится уведомление, и остаётся корейская версия.

## Список эпизодов

| Эпизод | Файлы | Название | Тип |
|---|---|---|---|
| 1 | `1_claim_question.html` | Заявок всего 1,5%: ловушка точности | Разбор · контрольных вопросов 4 |
| 2 | `2_data_cleaning.html` | Не удаляем, а исправляем: пропуски и выбросы | Метод · контрольных вопросов 3 |
| 3 | `3_five_models.html` | Пять моделей, пять границ | Анимация · контрольных вопросов 4 · регламент |
| 4 | `4_threshold_lab.html` | Лаборатория порогов и стоимости | Лаборатория · контрольных вопросов 3 · практических заданий 4 |
| 5 | `5_surrogate_tree.html` | Дерево, имитирующее лучшую модель | Разбор · контрольных вопросов 4 |
| 6 | `6_judge_app.html` | Справочник становится решением: приложение-судья | Итоги · контрольных вопросов 4 · регламент |

Главная страница `index.html` · эталон для преподавателя `answers.html` (#a1 … #a6)

## Папка

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## данные

- **Реальные открытые учебные данные** (Travel Insurance, 63 326 строк × 11 столбцов). Источник: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Эта серия **не создаёт синтетических данных и не увеличивает данные аугментацией (SMOTE и т.п.).** Дисбаланс (заявки 1,46%) решается через `class_weight='balanced'` и порог.
- Столбцы: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (цель предсказания)
- Обработка (эпизод 2, `clean()` в `code/common.py`): пропуск Gender → Unknown · Duration ≤ 0 → 22 (медиана), > 731 → 731 · Age > 100 → 36 (медиана) · Net Sales в верхних/нижних 0,1% → −112 ~ 399,6 · Commission в верхних 0,1% → 186,71 · Destination: 10 стран с наибольшим числом + OTHER. Строки не удаляются.
- Разбиение: стратифицированно 80:20, `random_state=42` → обучение 50 660 (заявок 742) / тест 12 666 (заявок 185). Номера строк записаны в `data/split.csv`.
- Базовая линия («никто не подаёт заявку»): точность на тесте 98,54%, полнота 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Внимание

Учебный пример; не является советом по страхованию, страховым взносам или выплатам. Реальные страховые решения и расчёт взносов следуют правилам регулятора и актуарным стандартам. Использование признаков, невыгодных отдельным группам (например, пола или возраста), может быть запрещено или ограничено.

---

<a id="vi"></a>

**[Tiếng Hàn](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (dự kiến dịch)

---
<a id="ko"></a>
# AI (Trí tuệ nhân tạo) x Kinh doanh #1 Insurtech_01_Mô hình phân loại

Đây là giáo trình tương tác xây dựng mô hình phân loại để dự đoán trước khách hàng sẽ yêu cầu bồi thường, dựa trên 63.326 hồ sơ đăng ký bảo hiểm du lịch tích lũy tại trung tâm bồi thường của công ty bảo hiểm. Chỉ cần bấm nút để làm theo, và có thể chạy nguyên mã đó trên Google Colab. Gồm sáu tập: xử lý giá trị thiếu và ngoại lai → so sánh năm mô hình → ngưỡng và chi phí → mô hình thay thế chuyển mô hình tốt nhất thành câu lệnh điều kiện → ứng dụng phán quyết.

- Viết bởi: Ahn Sangsun (Giám đốc điều hành M-Robo)
- Giấy phép: CC BY-NC 4.0 (mã, bài viết, hình). Dữ liệu tuân theo điều kiện của nguồn gốc.
- Địa chỉ công khai: https://adminmrobo.github.io/ai-biz-insurtech-01/ (tên kho lưu trữ do tác giả quyết định)

## Ngôn ngữ

| Ngôn ngữ | Thư mục | Trạng thái |
|---|---|---|
| 한국어 | `/` | Bản gốc |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Dự kiến dịch (sẽ dịch một lượt sau khi thêm hình nhân vật) |

Chọn ở hộp ngôn ngữ phía trên bên phải trang. Lựa chọn được ghi nhớ trong trình duyệt (`it1_lang`), cũng có thể thêm `?lang=xx` vào địa chỉ. Với bản ngôn ngữ chưa có, khi chọn chỉ hiện thông báo và vẫn ở bản tiếng Hàn.

## Danh sách tập

| Tập | Tệp | Tiêu đề | Loại |
|---|---|---|---|
| 1 | `1_claim_question.html` | Yêu cầu bồi thường chỉ 1,5%: cạm bẫy của độ chính xác | Dạng giải thích · 4 câu hỏi kiểm tra |
| 2 | `2_data_cleaning.html` | Đừng xóa, hãy sửa: giá trị thiếu và ngoại lai | Dạng phương pháp · 3 câu hỏi kiểm tra |
| 3 | `3_five_models.html` | Năm mô hình, năm ranh giới | Dạng hoạt hình · 4 câu hỏi kiểm tra · Hướng dẫn |
| 4 | `4_threshold_lab.html` | Phòng thí nghiệm ngưỡng và chi phí | Dạng phòng thí nghiệm · 3 câu hỏi kiểm tra · 4 bài thực hành |
| 5 | `5_surrogate_tree.html` | Cái cây bắt chước mô hình tốt nhất | Dạng giải thích · 4 câu hỏi kiểm tra |
| 6 | `6_judge_app.html` | Hướng dẫn chính là phán quyết: ứng dụng phán quyết bồi thường | Dạng tổng kết · 4 câu hỏi kiểm tra · Hướng dẫn |

Trang đầu `index.html` · Đáp án cho giảng viên `answers.html` (#a1 … #a6)

## Thư mục

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## Dữ liệu

- **Dữ liệu thực công khai dùng cho học tập** (Travel Insurance, 63.326 dòng × 11 cột). Nguồn gốc: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Loạt bài này **không tạo dữ liệu giả và không tăng cường dữ liệu (SMOTE v.v.).** Sự mất cân bằng (bồi thường 1,46%) được xử lý bằng `class_weight='balanced'` và ngưỡng.
- Cột: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (đối tượng dự đoán)
- Xử lý (tập 2, `clean()` trong `code/common.py`): Gender thiếu → Unknown · Duration ≤ 0 → 22 (trung vị), > 731 → 731 · Age > 100 → 36 (trung vị) · Net Sales top/bottom 0,1% → −112 ~ 399,6 · Commission top 0,1% → 186,71 · Destination top 10 nước + OTHER. Không xóa dòng nào.
- Chia dữ liệu: phân tầng 80:20, `random_state=42` → huấn luyện 50,660 (742 có yêu cầu bồi thường) / kiểm tra 12,666 (185 có yêu cầu bồi thường). Được ghi theo số dòng trong `data/split.csv`.
- Đường cơ sở ("tất cả không có yêu cầu bồi thường"): độ chính xác kiểm tra 98,54%, độ phủ 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Lưu ý

Đây là ví dụ phục vụ giáo dục, không phải tư vấn về việc mua bảo hiểm, phí bảo hiểm hay bồi thường. Thẩm định và định phí bảo hiểm thực tế tuân theo quy định giám sát và tiêu chuẩn tính toán bảo hiểm. Việc sử dụng các đặc điểm gây bất lợi cho một nhóm nào đó (ví dụ giới tính, tuổi) có thể bị cấm hoặc hạn chế.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский（翻訳予定）

---
<a id="ko"></a>
# AI（人工知能）× ビジネス #1 インシュアテック_01_分類モデル

保険会社の保険金センターに蓄積された旅行者保険の加入記録63,326件を使い、保険金を請求する顧客を事前に見分ける分類モデルを作るインタラクティブ教材です。ボタンを押すだけで追え、同じコードをGoogle Colabでそのまま実行できます。欠損値・外れ値の処理 → モデル五つの比較 → 閾値とコスト → 最良モデルを条件文に移す代理モデル → 判定アプリまで六話です。

- 文: 文 · Ahn Sangsun（株式会社M-Robo 代表）
- ライセンス: CC BY-NC 4.0（コード・文・図）。データは原出典の条件に従います。
- 公開アドレス: https://adminmrobo.github.io/ai-biz-insurtech-01/（リポジトリ名は作者が決めたもの）

## 言語

| 言語 | フォルダ | 状態 |
|---|---|---|
| 한국어 | `/` | 原本 |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | 翻訳予定（キャラクターの絵を入れた後にまとめて） |

ページ右上の言語ボックスで選びます。選択はブラウザに記憶され（`it1_lang`）、アドレスに `?lang=xx` を付けることもできます。まだない言語版を選ぶと案内が出て、韓国語版に留まります。

## 話の一覧

| 話 | ファイル | タイトル | 種類 |
|---|---|---|---|
| 1 | `1_claim_question.html` | 請求は1.5%：正解率の罠 | 解説型 · 確認問題4 |
| 2 | `2_data_cleaning.html` | 消さずに直す：欠損値と外れ値 | 方法型 · 確認問題3 |
| 3 | `3_five_models.html` | モデル五つ、境界五つ | アニメーション型 · 確認問題4 · ガイドライン |
| 4 | `4_threshold_lab.html` | 閾値とコストの実験室 | 実験室型 · 確認問題3 · 実験課題4 |
| 5 | `5_surrogate_tree.html` | 最良モデルをまねる木 | 解説型 · 確認問題4 |
| 6 | `6_judge_app.html` | 基準書がそのまま判定：請求判定アプリ | まとめ型 · 確認問題4 · ガイドライン |

トップ画面 `index.html` · 教育者用の正解 `answers.html`（#a1 … #a6）

## フォルダ

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## データ

- **実際に公開されている学習用データ**です（Travel Insurance、63,326行 × 11列）。原本: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- このシリーズは**仮想データを作ったり、データを水増し（SMOTEなど）したりはしません。** 不均衡（請求1.46%）は `class_weight='balanced'` と閾値で扱います。
- 列: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim（当てる対象）
- 処理（2話、`code/common.py` の `clean()`）: Gender欠損 → Unknown · Duration ≤ 0 → 22（中央値）、> 731 → 731 · Age > 100 → 36（中央値） · Net Sales 上下位0.1% → −112 〜 399.6 · Commission 上位0.1% → 186.71 · Destination 上位10か国 + OTHER。行は削除しません。
- 分け方: 層化80:20、`random_state=42` → 学習 50,660（請求742）/ 試験 12,666（請求185）。`data/split.csv` に行番号ごとに記録。
- 基準線（「すべて請求なし」）: 試験の正解率98.54%、再現率0%。
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## 注意

教育用の例であり、保険加入・保険料・保険金についての助言ではありません。実際の保険審査と保険料算定は監督規定と数理基準に従います。特定の集団に不利な特徴（例：性別・年齢）の利用は、禁止または制限される場合があります。

---

<a id="en"></a>

**[Korean](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (translation planned)

---
<a id="ko"></a>
# AI (Artificial Intelligence) x Business #1 Insurtech_01_Classification model

An interactive course that builds a classification model to identify, in advance, the customers likely to file an insurance claim, using 63,326 travel insurance records accumulated at an insurer's claims center. You follow along with button presses alone, and the same code runs as-is in Google Colab. It has six chapters: handling missing and outlying values → comparing five models → thresholds and costs → a surrogate model that moves the best model into conditional rules → a verdict app.

- Written by: Ahn Sangsun (CEO, M-Robo Inc.)
- License: CC BY-NC 4.0 (code, text, figures). The data follows the conditions of its original source.
- Public address: https://adminmrobo.github.io/ai-biz-insurtech-01/ (the repository name is chosen by the author)

## Language

| Language | Folder | Status |
|---|---|---|
| 한국어 | `/` | Original |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Translation planned (all at once after the character images are added) |

Choose from the language box at the top right of the page. The choice is remembered in the browser (`it1_lang`), and you can also add `?lang=xx` to the address. If you select a language version that does not exist yet, only a notice appears and you stay on the Korean version.

## Episode list

| Episode | Files | Title | Type |
|---|---|---|---|
| 1 | `1_claim_question.html` | Claims are only 1.5%: the trap of accuracy | Explanation type · 4 check questions |
| 2 | `2_data_cleaning.html` | Fix, don't delete: missing values and outliers | Method type · 3 check questions |
| 3 | `3_five_models.html` | Five models, five boundaries | Animation type · 4 check questions · guidelines |
| 4 | `4_threshold_lab.html` | Threshold & cost lab | Lab type · 3 check questions · 4 experiment tasks |
| 5 | `5_surrogate_tree.html` | The tree that imitates the best model | Explanation type · 4 check questions |
| 6 | `6_judge_app.html` | The rulebook is the judgment: claim judgment app | Summary type · 4 check questions · guidelines |

Home page `index.html` · instructor answers `answers.html` (#a1 … #a6)

## Folder

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## Data

- **Real, publicly available teaching data** (Travel Insurance, 63,326 rows × 11 columns). Source: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- This series **does not create synthetic data or augment the data (e.g., SMOTE).** The imbalance (1.46% claims) is handled with `class_weight='balanced'` and thresholds.
- Columns: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (the prediction target)
- Processing (Episode 2, `clean()` in `code/common.py`): Gender missing → Unknown · Duration ≤ 0 → 22 (median), > 731 → 731 · Age > 100 → 36 (median) · Net Sales top and bottom 0.1% → −112 to 399.6 · Commission top 0.1% → 186.71 · Destination top 10 countries + OTHER. No rows are deleted.
- Split: stratified 80:20, `random_state=42` → train 50,660 (742 claims) / test 12,666 (185 claims). Recorded per row number in `data/split.csv`.
- Baseline ("no claim for everyone"): test accuracy 98.54%, recall 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Caution

This is an educational example and not advice on buying insurance, insurance premiums, or claims. Actual insurance underwriting and premium setting follow supervisory regulations and actuarial standards. Using features that disadvantage specific groups (e.g., gender or age) may be prohibited or restricted.

---

<a id="zh"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский（翻訳予定）

---
<a id="ko"></a>
# AI（人工智能）x 商业 #1 保险科技_01_分类模型

这是一本交互式教材，用保险公司理赔中心积累的63,326条旅行保险投保记录，构建一个提前筛选出将会理赔的客户的分类模型。只需点按钮跟着做，同样的代码也能在 Google Colab 中原样运行。共六篇：缺失值·异常值处理 → 比较五个模型 → 阈值与成本 → 把最佳模型改写成条件语句的代理模型 → 判定应用。

- 撰文：撰文 · Ahn Sangsun（M-Robo 公司 CEO）
- 许可协议：CC BY-NC 4.0（代码、文字、图片）。数据遵循原始来源的条件。
- 公开地址：https://adminmrobo.github.io/ai-biz-insurtech-01/（仓库名由作者决定）

## 语言

| 语言 | 文件夹 | 状态 |
|---|---|---|
| 한국어 | `/` | 原文 |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | 翻译计划中（加入角色图片后一次完成） |

在页面右上角的语言框中选择。选择会记录在浏览器中（`it1_lang`），也可以在网址后加上 `?lang=xx`。选择尚未提供的语言版本时只会显示提示，并停留在韩文版。

## 集目录

| 集 | 文件 | 标题 | 类型 |
|---|---|---|---|
| 1 | `1_claim_question.html` | 索赔只占 1.5%：准确率的陷阱 | 讲解型 · 确认题 4 |
| 2 | `2_data_cleaning.html` | 不删，而是修正：缺失值与异常值 | 方法型 · 确认题 3 |
| 3 | `3_five_models.html` | 五个模型，五种边界 | 动画型 · 确认题 4 · 指南 |
| 4 | `4_threshold_lab.html` | 阈值与成本实验室 | 实验室型 · 确认题 3 · 实验作业 4 |
| 5 | `5_surrogate_tree.html` | 模仿最佳模型的决策树 | 讲解型 · 确认题 4 |
| 6 | `6_judge_app.html` | 标准即判定：索赔判定应用 | 总结型 · 确认题 4 · 指南 |

首页 `index.html` · 教育者答案 `answers.html`（#a1 … #a6）

## 文件夹

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## 数据

- 这是**真实的公开学习用数据**（Travel Insurance，63,326行 × 11列）。原始来源：https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- 本系列**不生成虚拟数据，也不做数据增强（如 SMOTE）**。不平衡（索赔 1.46%）通过 `class_weight='balanced'` 和阈值来处理。
- 列：Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim（预测目标）
- 处理（第 2 集，`code/common.py` 中的 `clean()`）：Gender 缺失 → Unknown · Duration ≤ 0 → 22（中位数），> 731 → 731 · Age > 100 → 36（中位数） · Net Sales 上下 0.1% → −112 ~ 399.6 · Commission 上 0.1% → 186.71 · Destination 取前 10 个国家 + OTHER。不删除任何行。
- 划分：分层 80:20，`random_state=42` → 学习 50,660（索赔 742）/ 测试 12,666（索赔 185）。按行号记录在 `data/split.csv` 中。
- 基准线（“全部回答无索赔”）：测试准确率 98.54%，召回率 0%。
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## 注意

这是教学用示例，不构成关于投保、保费或理赔的建议。实际的保险审核与保费计算遵循监管规定和精算标准。使用会对特定群体不利的特征（例如性别、年龄）可能被禁止或受到限制。

---

<a id="ja"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский（翻訳予定）

---
<a id="ko"></a>
# AI（人工知能）× ビジネス #1 インシュアテック_01_分類モデル

保険会社の保険金センターに蓄積された旅行者保険の加入記録63,326件を使い、保険金を請求する顧客を事前に見分ける分類モデルを作るインタラクティブ教材です。ボタンを押すだけで追え、同じコードをGoogle Colabでそのまま実行できます。欠損値・外れ値の処理 → モデル五つの比較 → 閾値とコスト → 最良モデルを条件文に移す代理モデル → 判定アプリまで六話です。

- 文: 文 · Ahn Sangsun（株式会社M-Robo 代表）
- ライセンス: CC BY-NC 4.0（コード・文・図）。データは原出典の条件に従います。
- 公開アドレス: https://adminmrobo.github.io/ai-biz-insurtech-01/（リポジトリ名は作者が決めたもの）

## 言語

| 言語 | フォルダ | 状態 |
|---|---|---|
| 한국어 | `/` | 原本 |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | 翻訳予定（キャラクターの絵を入れた後にまとめて） |

ページ右上の言語ボックスで選びます。選択はブラウザに記憶され（`it1_lang`）、アドレスに `?lang=xx` を付けることもできます。まだない言語版を選ぶと案内が出て、韓国語版に留まります。

## 話の一覧

| 話 | ファイル | タイトル | 種類 |
|---|---|---|---|
| 1 | `1_claim_question.html` | 請求は1.5%：正解率の罠 | 解説型 · 確認問題4 |
| 2 | `2_data_cleaning.html` | 消さずに直す：欠損値と外れ値 | 方法型 · 確認問題3 |
| 3 | `3_five_models.html` | モデル五つ、境界五つ | アニメーション型 · 確認問題4 · ガイドライン |
| 4 | `4_threshold_lab.html` | 閾値とコストの実験室 | 実験室型 · 確認問題3 · 実験課題4 |
| 5 | `5_surrogate_tree.html` | 最良モデルをまねる木 | 解説型 · 確認問題4 |
| 6 | `6_judge_app.html` | 基準書がそのまま判定：請求判定アプリ | まとめ型 · 確認問題4 · ガイドライン |

トップ画面 `index.html` · 教育者用の正解 `answers.html`（#a1 … #a6）

## フォルダ

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## データ

- **実際に公開されている学習用データ**です（Travel Insurance、63,326行 × 11列）。原本: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- このシリーズは**仮想データを作ったり、データを水増し（SMOTEなど）したりはしません。** 不均衡（請求1.46%）は `class_weight='balanced'` と閾値で扱います。
- 列: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim（当てる対象）
- 処理（2話、`code/common.py` の `clean()`）: Gender欠損 → Unknown · Duration ≤ 0 → 22（中央値）、> 731 → 731 · Age > 100 → 36（中央値） · Net Sales 上下位0.1% → −112 〜 399.6 · Commission 上位0.1% → 186.71 · Destination 上位10か国 + OTHER。行は削除しません。
- 分け方: 層化80:20、`random_state=42` → 学習 50,660（請求742）/ 試験 12,666（請求185）。`data/split.csv` に行番号ごとに記録。
- 基準線（「すべて請求なし」）: 試験の正解率98.54%、再現率0%。
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## 注意

教育用の例であり、保険加入・保険料・保険金についての助言ではありません。実際の保険審査と保険料算定は監督規定と数理基準に従います。特定の集団に不利な特徴（例：性別・年齢）の利用は、禁止または制限される場合があります。

---

<a id="uz"></a>

**[Koreyscha](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (tarjima kutilmoqda)

---
<a id="ko"></a>
# AI(sun'iy intellekt) x Biznes #1 Insurtech_01_tasnif modeli

Sug'urta kompaniyasining zarar boshqarmasida to'plangan 63,326 ta sayohat sug'urtasi yozuvi asosida, sug'urta puli da'vo qiladigan mijozlarni oldindan ajratadigan tasniflash modelini yaratadigan interaktiv qo'llanma. Tugmalar bosib kuzatasiz, xuddi shu kodni Google Colab'da to'g'ridan-to'g'ri ishga tushirishingiz mumkin. Yetishmayotgan qiymatlar va chetga chiqqan qiymatlarni hal qilish → beshta modelni solishtirish → chegara va xarajat → eng yaxshi modelni shartli operatorlarga o'tkazadigan vakil model → hukm ilovasi — jami olti qism.

- Matn: Ahn Sangsun (M-Robo kompaniyasi rahbari)
- Litsenziya: CC BY-NC 4.0 (kod, matn, rasmlar). Maʼlumot asl manba shartlariga boʻysunadi.
- Ochiq manzil: https://adminmrobo.github.io/ai-biz-insurtech-01/ (omborning nomini muallif belgilagan)

## Til

| Til | Jild | Holat |
|---|---|---|
| 한국어 | `/` | Asl |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Tarjima kutilmoqda (xarakter rasmlari qoʻyilgach, bir vaqtda) |

Sahifaning oʻng yuqorisidagi til qutisidan tanlang. Tanlov brauzerda saqlanadi (`it1_lang`), manzilga `?lang=xx` qoʻshsa ham boʻladi. Hali tayyor boʻlmagan til tanlansa, faqat xabar chiqadi va koreyscha versiyada qolinadi.

## Boblar roʻyxati

| Bob | Fayllar | Sarlavha | Turi |
|---|---|---|---|
| 1 | `1_claim_question.html` | Da'vo 1.5%: aniqlik tuzogʻi | Tushuntirish · tekshiruv savollari 4 |
| 2 | `2_data_cleaning.html` | Oʻchirmang, tuzating: boʻsh qiymatlar va chetga chiquvchilar | Usul · tekshiruv savollari 3 |
| 3 | `3_five_models.html` | Besh model, besh chegara | Animatsiya · tekshiruv savollari 4 · qoʻllanma |
| 4 | `4_threshold_lab.html` | Chegara va xarajat laboratoriyasi | Laboratoriya · tekshiruv savollari 3 · tajriba vazifalari 4 |
| 5 | `5_surrogate_tree.html` | Eng yaxshi modelga taqlid qiluvchi daraxt | Tushuntirish · tekshiruv savollari 4 |
| 6 | `6_judge_app.html` | Qo‘llanma hukm: da’vo hukm ilovasi | Yakun · tekshiruv savollari 4 · qoʻllanma |

Bosh sahifa `index.html` · oʻqituvchi uchun javoblar `answers.html` (#a1 … #a6)

## Jild

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## Maʼlumot

- Bu **haqiqiy, ochiq o'quv ma'lumotlari** (Travel Insurance, 63,326 qator × 11 ustun). Manba: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Bu seriya **sun'iy maʼlumot yaratmaydi va maʼlumotni koʻpaytirmaydi (SMOTE va boshqalar yoʻq).** Nomutanosiblik (da'vo 1.46%) `class_weight='balanced'` va chegara orqali hal qilinadi.
- Ustunlar: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (bashorat qilinadigan)
- Qayta ishlash (2-bob, `code/common.py`dagi `clean()`): Gender boʻsh → Unknown · Duration ≤ 0 → 22 (mediana), > 731 → 731 · Age > 100 → 36 (mediana) · Net Sales eng yuqori/quyi 0.1% → −112 ~ 399.6 · Commission eng yuqori 0.1% → 186.71 · Destination eng yuqori 10 mamlakat + OTHER. Qatorlar oʻchirilmaydi.
- Boʻlinish: qatlamli 80:20, `random_state=42` → oʻquv 50,660 (da'vo 742) / sinov 12,666 (da'vo 185). Har bir qator raqami `data/split.csv`da qayd etilgan.
- Bazaviy chiziq (“hammasi da'vo yoʻq”): sinov aniqligi 98.54%, eslab qolish 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Ogohlantirish

Bu taʼlim uchun misol boʻlib, sugʻurta olish, sugʻurta haqi yoki tovon boʻyicha maslahat emas. Haqiqiy sugʻurta tekshiruvi va sugʻurta haqini hisoblash nazorat qoidalari va aktuar mezonlariga amal qiladi. Muayyan guruhga zarar yetkazuvchi xususiyatlardan (masalan, jins yoki yosh) foydalanish taqiqlanishi yoki cheklanishi mumkin.

---

<a id="ru"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский（翻訳予定）

---
<a id="ko"></a>
# AI (искусственный интеллект) x Бизнес #1 Страхование_01_модель_классификации

Это интерактивное пособие по созданию модели классификации, которая по 63 326 записям о страховании путешествий из центра выплат страховой компании заранее отбирает клиентов, готовых подать заявление на выплату. Можно следовать, нажимая кнопки, и запускать тот же код в Google Colab. В шести частях: обработка пропусков и выбросов → сравнение пяти моделей → порог и стоимость → дерево правил, перенесённое из лучшей модели в условия → приложение для принятия решений.

- Текст: Ahn Sangsun (генеральный директор M-Robo)
- Лицензия: CC BY-NC 4.0 (код, текст, рисунки). Данные соответствуют условиям первоисточника.
- Публичный адрес: https://adminmrobo.github.io/ai-biz-insurtech-01/ (имя репозитория выбрал автор)

## Язык

| Язык | Папка | Статус |
|---|---|---|
| 한국어 | `/` | Оригинал |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Перевод в процессе (добавим за один раз после вставки рисунков персонажей) |

Выбирается в верхнем правом углу страницы. Выбор запоминается в браузере (`it1_lang`), а также можно добавить `?lang=xx` к адресу. Для языка, которого ещё нет, выводится уведомление, и остаётся корейская версия.

## Список эпизодов

| Эпизод | Файлы | Название | Тип |
|---|---|---|---|
| 1 | `1_claim_question.html` | Заявок всего 1,5%: ловушка точности | Разбор · контрольных вопросов 4 |
| 2 | `2_data_cleaning.html` | Не удаляем, а исправляем: пропуски и выбросы | Метод · контрольных вопросов 3 |
| 3 | `3_five_models.html` | Пять моделей, пять границ | Анимация · контрольных вопросов 4 · регламент |
| 4 | `4_threshold_lab.html` | Лаборатория порогов и стоимости | Лаборатория · контрольных вопросов 3 · практических заданий 4 |
| 5 | `5_surrogate_tree.html` | Дерево, имитирующее лучшую модель | Разбор · контрольных вопросов 4 |
| 6 | `6_judge_app.html` | Справочник становится решением: приложение-судья | Итоги · контрольных вопросов 4 · регламент |

Главная страница `index.html` · эталон для преподавателя `answers.html` (#a1 … #a6)

## Папка

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## данные

- **Реальные открытые учебные данные** (Travel Insurance, 63 326 строк × 11 столбцов). Источник: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Эта серия **не создаёт синтетических данных и не увеличивает данные аугментацией (SMOTE и т.п.).** Дисбаланс (заявки 1,46%) решается через `class_weight='balanced'` и порог.
- Столбцы: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (цель предсказания)
- Обработка (эпизод 2, `clean()` в `code/common.py`): пропуск Gender → Unknown · Duration ≤ 0 → 22 (медиана), > 731 → 731 · Age > 100 → 36 (медиана) · Net Sales в верхних/нижних 0,1% → −112 ~ 399,6 · Commission в верхних 0,1% → 186,71 · Destination: 10 стран с наибольшим числом + OTHER. Строки не удаляются.
- Разбиение: стратифицированно 80:20, `random_state=42` → обучение 50 660 (заявок 742) / тест 12 666 (заявок 185). Номера строк записаны в `data/split.csv`.
- Базовая линия («никто не подаёт заявку»): точность на тесте 98,54%, полнота 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Внимание

Учебный пример; не является советом по страхованию, страховым взносам или выплатам. Реальные страховые решения и расчёт взносов следуют правилам регулятора и актуарным стандартам. Использование признаков, невыгодных отдельным группам (например, пола или возраста), может быть запрещено или ограничено.

---

<a id="vi"></a>

**[Tiếng Hàn](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (dự kiến dịch)

---
<a id="ko"></a>
# AI (Trí tuệ nhân tạo) x Kinh doanh #1 Insurtech_01_Mô hình phân loại

Đây là giáo trình tương tác xây dựng mô hình phân loại để dự đoán trước khách hàng sẽ yêu cầu bồi thường, dựa trên 63.326 hồ sơ đăng ký bảo hiểm du lịch tích lũy tại trung tâm bồi thường của công ty bảo hiểm. Chỉ cần bấm nút để làm theo, và có thể chạy nguyên mã đó trên Google Colab. Gồm sáu tập: xử lý giá trị thiếu và ngoại lai → so sánh năm mô hình → ngưỡng và chi phí → mô hình thay thế chuyển mô hình tốt nhất thành câu lệnh điều kiện → ứng dụng phán quyết.

- Viết bởi: Ahn Sangsun (Giám đốc điều hành M-Robo)
- Giấy phép: CC BY-NC 4.0 (mã, bài viết, hình). Dữ liệu tuân theo điều kiện của nguồn gốc.
- Địa chỉ công khai: https://adminmrobo.github.io/ai-biz-insurtech-01/ (tên kho lưu trữ do tác giả quyết định)

## Ngôn ngữ

| Ngôn ngữ | Thư mục | Trạng thái |
|---|---|---|
| 한국어 | `/` | Bản gốc |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Dự kiến dịch (sẽ dịch một lượt sau khi thêm hình nhân vật) |

Chọn ở hộp ngôn ngữ phía trên bên phải trang. Lựa chọn được ghi nhớ trong trình duyệt (`it1_lang`), cũng có thể thêm `?lang=xx` vào địa chỉ. Với bản ngôn ngữ chưa có, khi chọn chỉ hiện thông báo và vẫn ở bản tiếng Hàn.

## Danh sách tập

| Tập | Tệp | Tiêu đề | Loại |
|---|---|---|---|
| 1 | `1_claim_question.html` | Yêu cầu bồi thường chỉ 1,5%: cạm bẫy của độ chính xác | Dạng giải thích · 4 câu hỏi kiểm tra |
| 2 | `2_data_cleaning.html` | Đừng xóa, hãy sửa: giá trị thiếu và ngoại lai | Dạng phương pháp · 3 câu hỏi kiểm tra |
| 3 | `3_five_models.html` | Năm mô hình, năm ranh giới | Dạng hoạt hình · 4 câu hỏi kiểm tra · Hướng dẫn |
| 4 | `4_threshold_lab.html` | Phòng thí nghiệm ngưỡng và chi phí | Dạng phòng thí nghiệm · 3 câu hỏi kiểm tra · 4 bài thực hành |
| 5 | `5_surrogate_tree.html` | Cái cây bắt chước mô hình tốt nhất | Dạng giải thích · 4 câu hỏi kiểm tra |
| 6 | `6_judge_app.html` | Hướng dẫn chính là phán quyết: ứng dụng phán quyết bồi thường | Dạng tổng kết · 4 câu hỏi kiểm tra · Hướng dẫn |

Trang đầu `index.html` · Đáp án cho giảng viên `answers.html` (#a1 … #a6)

## Thư mục

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## Dữ liệu

- **Dữ liệu thực công khai dùng cho học tập** (Travel Insurance, 63.326 dòng × 11 cột). Nguồn gốc: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Loạt bài này **không tạo dữ liệu giả và không tăng cường dữ liệu (SMOTE v.v.).** Sự mất cân bằng (bồi thường 1,46%) được xử lý bằng `class_weight='balanced'` và ngưỡng.
- Cột: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (đối tượng dự đoán)
- Xử lý (tập 2, `clean()` trong `code/common.py`): Gender thiếu → Unknown · Duration ≤ 0 → 22 (trung vị), > 731 → 731 · Age > 100 → 36 (trung vị) · Net Sales top/bottom 0,1% → −112 ~ 399,6 · Commission top 0,1% → 186,71 · Destination top 10 nước + OTHER. Không xóa dòng nào.
- Chia dữ liệu: phân tầng 80:20, `random_state=42` → huấn luyện 50,660 (742 có yêu cầu bồi thường) / kiểm tra 12,666 (185 có yêu cầu bồi thường). Được ghi theo số dòng trong `data/split.csv`.
- Đường cơ sở ("tất cả không có yêu cầu bồi thường"): độ chính xác kiểm tra 98,54%, độ phủ 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Lưu ý

Đây là ví dụ phục vụ giáo dục, không phải tư vấn về việc mua bảo hiểm, phí bảo hiểm hay bồi thường. Thẩm định và định phí bảo hiểm thực tế tuân theo quy định giám sát và tiêu chuẩn tính toán bảo hiểm. Việc sử dụng các đặc điểm gây bất lợi cho một nhóm nào đó (ví dụ giới tính, tuổi) có thể bị cấm hoặc hạn chế.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[Koreyscha](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (tarjima kutilmoqda)

---
<a id="ko"></a>
# AI(sun'iy intellekt) x Biznes #1 Insurtech_01_tasnif modeli

Sug'urta kompaniyasining zarar boshqarmasida to'plangan 63,326 ta sayohat sug'urtasi yozuvi asosida, sug'urta puli da'vo qiladigan mijozlarni oldindan ajratadigan tasniflash modelini yaratadigan interaktiv qo'llanma. Tugmalar bosib kuzatasiz, xuddi shu kodni Google Colab'da to'g'ridan-to'g'ri ishga tushirishingiz mumkin. Yetishmayotgan qiymatlar va chetga chiqqan qiymatlarni hal qilish → beshta modelni solishtirish → chegara va xarajat → eng yaxshi modelni shartli operatorlarga o'tkazadigan vakil model → hukm ilovasi — jami olti qism.

- Matn: Ahn Sangsun (M-Robo kompaniyasi rahbari)
- Litsenziya: CC BY-NC 4.0 (kod, matn, rasmlar). Maʼlumot asl manba shartlariga boʻysunadi.
- Ochiq manzil: https://adminmrobo.github.io/ai-biz-insurtech-01/ (omborning nomini muallif belgilagan)

## Til

| Til | Jild | Holat |
|---|---|---|
| 한국어 | `/` | Asl |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Tarjima kutilmoqda (xarakter rasmlari qoʻyilgach, bir vaqtda) |

Sahifaning oʻng yuqorisidagi til qutisidan tanlang. Tanlov brauzerda saqlanadi (`it1_lang`), manzilga `?lang=xx` qoʻshsa ham boʻladi. Hali tayyor boʻlmagan til tanlansa, faqat xabar chiqadi va koreyscha versiyada qolinadi.

## Boblar roʻyxati

| Bob | Fayllar | Sarlavha | Turi |
|---|---|---|---|
| 1 | `1_claim_question.html` | Da'vo 1.5%: aniqlik tuzogʻi | Tushuntirish · tekshiruv savollari 4 |
| 2 | `2_data_cleaning.html` | Oʻchirmang, tuzating: boʻsh qiymatlar va chetga chiquvchilar | Usul · tekshiruv savollari 3 |
| 3 | `3_five_models.html` | Besh model, besh chegara | Animatsiya · tekshiruv savollari 4 · qoʻllanma |
| 4 | `4_threshold_lab.html` | Chegara va xarajat laboratoriyasi | Laboratoriya · tekshiruv savollari 3 · tajriba vazifalari 4 |
| 5 | `5_surrogate_tree.html` | Eng yaxshi modelga taqlid qiluvchi daraxt | Tushuntirish · tekshiruv savollari 4 |
| 6 | `6_judge_app.html` | Qo‘llanma hukm: da’vo hukm ilovasi | Yakun · tekshiruv savollari 4 · qoʻllanma |

Bosh sahifa `index.html` · oʻqituvchi uchun javoblar `answers.html` (#a1 … #a6)

## Jild

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## Maʼlumot

- Bu **haqiqiy, ochiq o'quv ma'lumotlari** (Travel Insurance, 63,326 qator × 11 ustun). Manba: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Bu seriya **sun'iy maʼlumot yaratmaydi va maʼlumotni koʻpaytirmaydi (SMOTE va boshqalar yoʻq).** Nomutanosiblik (da'vo 1.46%) `class_weight='balanced'` va chegara orqali hal qilinadi.
- Ustunlar: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (bashorat qilinadigan)
- Qayta ishlash (2-bob, `code/common.py`dagi `clean()`): Gender boʻsh → Unknown · Duration ≤ 0 → 22 (mediana), > 731 → 731 · Age > 100 → 36 (mediana) · Net Sales eng yuqori/quyi 0.1% → −112 ~ 399.6 · Commission eng yuqori 0.1% → 186.71 · Destination eng yuqori 10 mamlakat + OTHER. Qatorlar oʻchirilmaydi.
- Boʻlinish: qatlamli 80:20, `random_state=42` → oʻquv 50,660 (da'vo 742) / sinov 12,666 (da'vo 185). Har bir qator raqami `data/split.csv`da qayd etilgan.
- Bazaviy chiziq (“hammasi da'vo yoʻq”): sinov aniqligi 98.54%, eslab qolish 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Ogohlantirish

Bu taʼlim uchun misol boʻlib, sugʻurta olish, sugʻurta haqi yoki tovon boʻyicha maslahat emas. Haqiqiy sugʻurta tekshiruvi va sugʻurta haqini hisoblash nazorat qoidalari va aktuar mezonlariga amal qiladi. Muayyan guruhga zarar yetkazuvchi xususiyatlardan (masalan, jins yoki yosh) foydalanish taqiqlanishi yoki cheklanishi mumkin.

---

<a id="en"></a>

**[Korean](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (translation planned)

---
<a id="ko"></a>
# AI (Artificial Intelligence) x Business #1 Insurtech_01_Classification model

An interactive course that builds a classification model to identify, in advance, the customers likely to file an insurance claim, using 63,326 travel insurance records accumulated at an insurer's claims center. You follow along with button presses alone, and the same code runs as-is in Google Colab. It has six chapters: handling missing and outlying values → comparing five models → thresholds and costs → a surrogate model that moves the best model into conditional rules → a verdict app.

- Written by: Ahn Sangsun (CEO, M-Robo Inc.)
- License: CC BY-NC 4.0 (code, text, figures). The data follows the conditions of its original source.
- Public address: https://adminmrobo.github.io/ai-biz-insurtech-01/ (the repository name is chosen by the author)

## Language

| Language | Folder | Status |
|---|---|---|
| 한국어 | `/` | Original |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Translation planned (all at once after the character images are added) |

Choose from the language box at the top right of the page. The choice is remembered in the browser (`it1_lang`), and you can also add `?lang=xx` to the address. If you select a language version that does not exist yet, only a notice appears and you stay on the Korean version.

## Episode list

| Episode | Files | Title | Type |
|---|---|---|---|
| 1 | `1_claim_question.html` | Claims are only 1.5%: the trap of accuracy | Explanation type · 4 check questions |
| 2 | `2_data_cleaning.html` | Fix, don't delete: missing values and outliers | Method type · 3 check questions |
| 3 | `3_five_models.html` | Five models, five boundaries | Animation type · 4 check questions · guidelines |
| 4 | `4_threshold_lab.html` | Threshold & cost lab | Lab type · 3 check questions · 4 experiment tasks |
| 5 | `5_surrogate_tree.html` | The tree that imitates the best model | Explanation type · 4 check questions |
| 6 | `6_judge_app.html` | The rulebook is the judgment: claim judgment app | Summary type · 4 check questions · guidelines |

Home page `index.html` · instructor answers `answers.html` (#a1 … #a6)

## Folder

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## Data

- **Real, publicly available teaching data** (Travel Insurance, 63,326 rows × 11 columns). Source: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- This series **does not create synthetic data or augment the data (e.g., SMOTE).** The imbalance (1.46% claims) is handled with `class_weight='balanced'` and thresholds.
- Columns: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (the prediction target)
- Processing (Episode 2, `clean()` in `code/common.py`): Gender missing → Unknown · Duration ≤ 0 → 22 (median), > 731 → 731 · Age > 100 → 36 (median) · Net Sales top and bottom 0.1% → −112 to 399.6 · Commission top 0.1% → 186.71 · Destination top 10 countries + OTHER. No rows are deleted.
- Split: stratified 80:20, `random_state=42` → train 50,660 (742 claims) / test 12,666 (185 claims). Recorded per row number in `data/split.csv`.
- Baseline ("no claim for everyone"): test accuracy 98.54%, recall 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Caution

This is an educational example and not advice on buying insurance, insurance premiums, or claims. Actual insurance underwriting and premium setting follow supervisory regulations and actuarial standards. Using features that disadvantage specific groups (e.g., gender or age) may be prohibited or restricted.

---

<a id="zh"></a>

**[Koreyscha](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (tarjima kutilmoqda)

---
<a id="ko"></a>
# AI（人工智能）x 商业 #1 保险科技_01_分类模型

这是一本交互式教材，用保险公司理赔中心积累的63,326条旅行保险投保记录，构建一个提前筛选出将会理赔的客户的分类模型。只需点按钮跟着做，同样的代码也能在 Google Colab 中原样运行。共六篇：缺失值·异常值处理 → 比较五个模型 → 阈值与成本 → 把最佳模型改写成条件语句的代理模型 → 判定应用。

- 撰文：撰文 · Ahn Sangsun（M-Robo 公司 CEO）
- 许可协议：CC BY-NC 4.0（代码、文字、图片）。数据遵循原始来源的条件。
- 公开地址：https://adminmrobo.github.io/ai-biz-insurtech-01/（仓库名由作者决定）

## 语言

| 语言 | 文件夹 | 状态 |
|---|---|---|
| 한국어 | `/` | 原文 |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | 翻译计划中（加入角色图片后一次完成） |

在页面右上角的语言框中选择。选择会记录在浏览器中（`it1_lang`），也可以在网址后加上 `?lang=xx`。选择尚未提供的语言版本时只会显示提示，并停留在韩文版。

## 集目录

| 集 | 文件 | 标题 | 类型 |
|---|---|---|---|
| 1 | `1_claim_question.html` | 索赔只占 1.5%：准确率的陷阱 | 讲解型 · 确认题 4 |
| 2 | `2_data_cleaning.html` | 不删，而是修正：缺失值与异常值 | 方法型 · 确认题 3 |
| 3 | `3_five_models.html` | 五个模型，五种边界 | 动画型 · 确认题 4 · 指南 |
| 4 | `4_threshold_lab.html` | 阈值与成本实验室 | 实验室型 · 确认题 3 · 实验作业 4 |
| 5 | `5_surrogate_tree.html` | 模仿最佳模型的决策树 | 讲解型 · 确认题 4 |
| 6 | `6_judge_app.html` | 标准即判定：索赔判定应用 | 总结型 · 确认题 4 · 指南 |

首页 `index.html` · 教育者答案 `answers.html`（#a1 … #a6）

## 文件夹

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## 数据

- 这是**真实的公开学习用数据**（Travel Insurance，63,326行 × 11列）。原始来源：https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- 本系列**不生成虚拟数据，也不做数据增强（如 SMOTE）**。不平衡（索赔 1.46%）通过 `class_weight='balanced'` 和阈值来处理。
- 列：Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim（预测目标）
- 处理（第 2 集，`code/common.py` 中的 `clean()`）：Gender 缺失 → Unknown · Duration ≤ 0 → 22（中位数），> 731 → 731 · Age > 100 → 36（中位数） · Net Sales 上下 0.1% → −112 ~ 399.6 · Commission 上 0.1% → 186.71 · Destination 取前 10 个国家 + OTHER。不删除任何行。
- 划分：分层 80:20，`random_state=42` → 学习 50,660（索赔 742）/ 测试 12,666（索赔 185）。按行号记录在 `data/split.csv` 中。
- 基准线（“全部回答无索赔”）：测试准确率 98.54%，召回率 0%。
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## 注意

这是教学用示例，不构成关于投保、保费或理赔的建议。实际的保险审核与保费计算遵循监管规定和精算标准。使用会对特定群体不利的特征（例如性别、年龄）可能被禁止或受到限制。

---

<a id="ja"></a>

**[Koreyscha](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (tarjima kutilmoqda)

---
<a id="ko"></a>
# AI（人工知能）× ビジネス #1 インシュアテック_01_分類モデル

保険会社の保険金センターに蓄積された旅行者保険の加入記録63,326件を使い、保険金を請求する顧客を事前に見分ける分類モデルを作るインタラクティブ教材です。ボタンを押すだけで追え、同じコードをGoogle Colabでそのまま実行できます。欠損値・外れ値の処理 → モデル五つの比較 → 閾値とコスト → 最良モデルを条件文に移す代理モデル → 判定アプリまで六話です。

- 文: 文 · Ahn Sangsun（株式会社M-Robo 代表）
- ライセンス: CC BY-NC 4.0（コード・文・図）。データは原出典の条件に従います。
- 公開アドレス: https://adminmrobo.github.io/ai-biz-insurtech-01/（リポジトリ名は作者が決めたもの）

## 言語

| 言語 | フォルダ | 状態 |
|---|---|---|
| 한국어 | `/` | 原本 |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | 翻訳予定（キャラクターの絵を入れた後にまとめて） |

ページ右上の言語ボックスで選びます。選択はブラウザに記憶され（`it1_lang`）、アドレスに `?lang=xx` を付けることもできます。まだない言語版を選ぶと案内が出て、韓国語版に留まります。

## 話の一覧

| 話 | ファイル | タイトル | 種類 |
|---|---|---|---|
| 1 | `1_claim_question.html` | 請求は1.5%：正解率の罠 | 解説型 · 確認問題4 |
| 2 | `2_data_cleaning.html` | 消さずに直す：欠損値と外れ値 | 方法型 · 確認問題3 |
| 3 | `3_five_models.html` | モデル五つ、境界五つ | アニメーション型 · 確認問題4 · ガイドライン |
| 4 | `4_threshold_lab.html` | 閾値とコストの実験室 | 実験室型 · 確認問題3 · 実験課題4 |
| 5 | `5_surrogate_tree.html` | 最良モデルをまねる木 | 解説型 · 確認問題4 |
| 6 | `6_judge_app.html` | 基準書がそのまま判定：請求判定アプリ | まとめ型 · 確認問題4 · ガイドライン |

トップ画面 `index.html` · 教育者用の正解 `answers.html`（#a1 … #a6）

## フォルダ

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## データ

- **実際に公開されている学習用データ**です（Travel Insurance、63,326行 × 11列）。原本: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- このシリーズは**仮想データを作ったり、データを水増し（SMOTEなど）したりはしません。** 不均衡（請求1.46%）は `class_weight='balanced'` と閾値で扱います。
- 列: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim（当てる対象）
- 処理（2話、`code/common.py` の `clean()`）: Gender欠損 → Unknown · Duration ≤ 0 → 22（中央値）、> 731 → 731 · Age > 100 → 36（中央値） · Net Sales 上下位0.1% → −112 〜 399.6 · Commission 上位0.1% → 186.71 · Destination 上位10か国 + OTHER。行は削除しません。
- 分け方: 層化80:20、`random_state=42` → 学習 50,660（請求742）/ 試験 12,666（請求185）。`data/split.csv` に行番号ごとに記録。
- 基準線（「すべて請求なし」）: 試験の正解率98.54%、再現率0%。
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## 注意

教育用の例であり、保険加入・保険料・保険金についての助言ではありません。実際の保険審査と保険料算定は監督規定と数理基準に従います。特定の集団に不利な特徴（例：性別・年齢）の利用は、禁止または制限される場合があります。

---

<a id="uz"></a>

**[Koreyscha](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (tarjima kutilmoqda)

---
<a id="ko"></a>
# AI(sun'iy intellekt) x Biznes #1 Insurtech_01_tasnif modeli

Sug'urta kompaniyasining zarar boshqarmasida to'plangan 63,326 ta sayohat sug'urtasi yozuvi asosida, sug'urta puli da'vo qiladigan mijozlarni oldindan ajratadigan tasniflash modelini yaratadigan interaktiv qo'llanma. Tugmalar bosib kuzatasiz, xuddi shu kodni Google Colab'da to'g'ridan-to'g'ri ishga tushirishingiz mumkin. Yetishmayotgan qiymatlar va chetga chiqqan qiymatlarni hal qilish → beshta modelni solishtirish → chegara va xarajat → eng yaxshi modelni shartli operatorlarga o'tkazadigan vakil model → hukm ilovasi — jami olti qism.

- Matn: Ahn Sangsun (M-Robo kompaniyasi rahbari)
- Litsenziya: CC BY-NC 4.0 (kod, matn, rasmlar). Maʼlumot asl manba shartlariga boʻysunadi.
- Ochiq manzil: https://adminmrobo.github.io/ai-biz-insurtech-01/ (omborning nomini muallif belgilagan)

## Til

| Til | Jild | Holat |
|---|---|---|
| 한국어 | `/` | Asl |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Tarjima kutilmoqda (xarakter rasmlari qoʻyilgach, bir vaqtda) |

Sahifaning oʻng yuqorisidagi til qutisidan tanlang. Tanlov brauzerda saqlanadi (`it1_lang`), manzilga `?lang=xx` qoʻshsa ham boʻladi. Hali tayyor boʻlmagan til tanlansa, faqat xabar chiqadi va koreyscha versiyada qolinadi.

## Boblar roʻyxati

| Bob | Fayllar | Sarlavha | Turi |
|---|---|---|---|
| 1 | `1_claim_question.html` | Da'vo 1.5%: aniqlik tuzogʻi | Tushuntirish · tekshiruv savollari 4 |
| 2 | `2_data_cleaning.html` | Oʻchirmang, tuzating: boʻsh qiymatlar va chetga chiquvchilar | Usul · tekshiruv savollari 3 |
| 3 | `3_five_models.html` | Besh model, besh chegara | Animatsiya · tekshiruv savollari 4 · qoʻllanma |
| 4 | `4_threshold_lab.html` | Chegara va xarajat laboratoriyasi | Laboratoriya · tekshiruv savollari 3 · tajriba vazifalari 4 |
| 5 | `5_surrogate_tree.html` | Eng yaxshi modelga taqlid qiluvchi daraxt | Tushuntirish · tekshiruv savollari 4 |
| 6 | `6_judge_app.html` | Qo‘llanma hukm: da’vo hukm ilovasi | Yakun · tekshiruv savollari 4 · qoʻllanma |

Bosh sahifa `index.html` · oʻqituvchi uchun javoblar `answers.html` (#a1 … #a6)

## Jild

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## Maʼlumot

- Bu **haqiqiy, ochiq o'quv ma'lumotlari** (Travel Insurance, 63,326 qator × 11 ustun). Manba: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Bu seriya **sun'iy maʼlumot yaratmaydi va maʼlumotni koʻpaytirmaydi (SMOTE va boshqalar yoʻq).** Nomutanosiblik (da'vo 1.46%) `class_weight='balanced'` va chegara orqali hal qilinadi.
- Ustunlar: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (bashorat qilinadigan)
- Qayta ishlash (2-bob, `code/common.py`dagi `clean()`): Gender boʻsh → Unknown · Duration ≤ 0 → 22 (mediana), > 731 → 731 · Age > 100 → 36 (mediana) · Net Sales eng yuqori/quyi 0.1% → −112 ~ 399.6 · Commission eng yuqori 0.1% → 186.71 · Destination eng yuqori 10 mamlakat + OTHER. Qatorlar oʻchirilmaydi.
- Boʻlinish: qatlamli 80:20, `random_state=42` → oʻquv 50,660 (da'vo 742) / sinov 12,666 (da'vo 185). Har bir qator raqami `data/split.csv`da qayd etilgan.
- Bazaviy chiziq (“hammasi da'vo yoʻq”): sinov aniqligi 98.54%, eslab qolish 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Ogohlantirish

Bu taʼlim uchun misol boʻlib, sugʻurta olish, sugʻurta haqi yoki tovon boʻyicha maslahat emas. Haqiqiy sugʻurta tekshiruvi va sugʻurta haqini hisoblash nazorat qoidalari va aktuar mezonlariga amal qiladi. Muayyan guruhga zarar yetkazuvchi xususiyatlardan (masalan, jins yoki yosh) foydalanish taqiqlanishi yoki cheklanishi mumkin.

---

<a id="ru"></a>

**[Koreyscha](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (tarjima kutilmoqda)

---
<a id="ko"></a>
# AI (искусственный интеллект) x Бизнес #1 Страхование_01_модель_классификации

Это интерактивное пособие по созданию модели классификации, которая по 63 326 записям о страховании путешествий из центра выплат страховой компании заранее отбирает клиентов, готовых подать заявление на выплату. Можно следовать, нажимая кнопки, и запускать тот же код в Google Colab. В шести частях: обработка пропусков и выбросов → сравнение пяти моделей → порог и стоимость → дерево правил, перенесённое из лучшей модели в условия → приложение для принятия решений.

- Текст: Ahn Sangsun (генеральный директор M-Robo)
- Лицензия: CC BY-NC 4.0 (код, текст, рисунки). Данные соответствуют условиям первоисточника.
- Публичный адрес: https://adminmrobo.github.io/ai-biz-insurtech-01/ (имя репозитория выбрал автор)

## Язык

| Язык | Папка | Статус |
|---|---|---|
| 한국어 | `/` | Оригинал |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Перевод в процессе (добавим за один раз после вставки рисунков персонажей) |

Выбирается в верхнем правом углу страницы. Выбор запоминается в браузере (`it1_lang`), а также можно добавить `?lang=xx` к адресу. Для языка, которого ещё нет, выводится уведомление, и остаётся корейская версия.

## Список эпизодов

| Эпизод | Файлы | Название | Тип |
|---|---|---|---|
| 1 | `1_claim_question.html` | Заявок всего 1,5%: ловушка точности | Разбор · контрольных вопросов 4 |
| 2 | `2_data_cleaning.html` | Не удаляем, а исправляем: пропуски и выбросы | Метод · контрольных вопросов 3 |
| 3 | `3_five_models.html` | Пять моделей, пять границ | Анимация · контрольных вопросов 4 · регламент |
| 4 | `4_threshold_lab.html` | Лаборатория порогов и стоимости | Лаборатория · контрольных вопросов 3 · практических заданий 4 |
| 5 | `5_surrogate_tree.html` | Дерево, имитирующее лучшую модель | Разбор · контрольных вопросов 4 |
| 6 | `6_judge_app.html` | Справочник становится решением: приложение-судья | Итоги · контрольных вопросов 4 · регламент |

Главная страница `index.html` · эталон для преподавателя `answers.html` (#a1 … #a6)

## Папка

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## данные

- **Реальные открытые учебные данные** (Travel Insurance, 63 326 строк × 11 столбцов). Источник: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Эта серия **не создаёт синтетических данных и не увеличивает данные аугментацией (SMOTE и т.п.).** Дисбаланс (заявки 1,46%) решается через `class_weight='balanced'` и порог.
- Столбцы: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (цель предсказания)
- Обработка (эпизод 2, `clean()` в `code/common.py`): пропуск Gender → Unknown · Duration ≤ 0 → 22 (медиана), > 731 → 731 · Age > 100 → 36 (медиана) · Net Sales в верхних/нижних 0,1% → −112 ~ 399,6 · Commission в верхних 0,1% → 186,71 · Destination: 10 стран с наибольшим числом + OTHER. Строки не удаляются.
- Разбиение: стратифицированно 80:20, `random_state=42` → обучение 50 660 (заявок 742) / тест 12 666 (заявок 185). Номера строк записаны в `data/split.csv`.
- Базовая линия («никто не подаёт заявку»): точность на тесте 98,54%, полнота 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Внимание

Учебный пример; не является советом по страхованию, страховым взносам или выплатам. Реальные страховые решения и расчёт взносов следуют правилам регулятора и актуарным стандартам. Использование признаков, невыгодных отдельным группам (например, пола или возраста), может быть запрещено или ограничено.

---

<a id="vi"></a>

**[Tiếng Hàn](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (dự kiến dịch)

---
<a id="ko"></a>
# AI (Trí tuệ nhân tạo) x Kinh doanh #1 Insurtech_01_Mô hình phân loại

Đây là giáo trình tương tác xây dựng mô hình phân loại để dự đoán trước khách hàng sẽ yêu cầu bồi thường, dựa trên 63.326 hồ sơ đăng ký bảo hiểm du lịch tích lũy tại trung tâm bồi thường của công ty bảo hiểm. Chỉ cần bấm nút để làm theo, và có thể chạy nguyên mã đó trên Google Colab. Gồm sáu tập: xử lý giá trị thiếu và ngoại lai → so sánh năm mô hình → ngưỡng và chi phí → mô hình thay thế chuyển mô hình tốt nhất thành câu lệnh điều kiện → ứng dụng phán quyết.

- Viết bởi: Ahn Sangsun (Giám đốc điều hành M-Robo)
- Giấy phép: CC BY-NC 4.0 (mã, bài viết, hình). Dữ liệu tuân theo điều kiện của nguồn gốc.
- Địa chỉ công khai: https://adminmrobo.github.io/ai-biz-insurtech-01/ (tên kho lưu trữ do tác giả quyết định)

## Ngôn ngữ

| Ngôn ngữ | Thư mục | Trạng thái |
|---|---|---|
| 한국어 | `/` | Bản gốc |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Dự kiến dịch (sẽ dịch một lượt sau khi thêm hình nhân vật) |

Chọn ở hộp ngôn ngữ phía trên bên phải trang. Lựa chọn được ghi nhớ trong trình duyệt (`it1_lang`), cũng có thể thêm `?lang=xx` vào địa chỉ. Với bản ngôn ngữ chưa có, khi chọn chỉ hiện thông báo và vẫn ở bản tiếng Hàn.

## Danh sách tập

| Tập | Tệp | Tiêu đề | Loại |
|---|---|---|---|
| 1 | `1_claim_question.html` | Yêu cầu bồi thường chỉ 1,5%: cạm bẫy của độ chính xác | Dạng giải thích · 4 câu hỏi kiểm tra |
| 2 | `2_data_cleaning.html` | Đừng xóa, hãy sửa: giá trị thiếu và ngoại lai | Dạng phương pháp · 3 câu hỏi kiểm tra |
| 3 | `3_five_models.html` | Năm mô hình, năm ranh giới | Dạng hoạt hình · 4 câu hỏi kiểm tra · Hướng dẫn |
| 4 | `4_threshold_lab.html` | Phòng thí nghiệm ngưỡng và chi phí | Dạng phòng thí nghiệm · 3 câu hỏi kiểm tra · 4 bài thực hành |
| 5 | `5_surrogate_tree.html` | Cái cây bắt chước mô hình tốt nhất | Dạng giải thích · 4 câu hỏi kiểm tra |
| 6 | `6_judge_app.html` | Hướng dẫn chính là phán quyết: ứng dụng phán quyết bồi thường | Dạng tổng kết · 4 câu hỏi kiểm tra · Hướng dẫn |

Trang đầu `index.html` · Đáp án cho giảng viên `answers.html` (#a1 … #a6)

## Thư mục

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## Dữ liệu

- **Dữ liệu thực công khai dùng cho học tập** (Travel Insurance, 63.326 dòng × 11 cột). Nguồn gốc: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Loạt bài này **không tạo dữ liệu giả và không tăng cường dữ liệu (SMOTE v.v.).** Sự mất cân bằng (bồi thường 1,46%) được xử lý bằng `class_weight='balanced'` và ngưỡng.
- Cột: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (đối tượng dự đoán)
- Xử lý (tập 2, `clean()` trong `code/common.py`): Gender thiếu → Unknown · Duration ≤ 0 → 22 (trung vị), > 731 → 731 · Age > 100 → 36 (trung vị) · Net Sales top/bottom 0,1% → −112 ~ 399,6 · Commission top 0,1% → 186,71 · Destination top 10 nước + OTHER. Không xóa dòng nào.
- Chia dữ liệu: phân tầng 80:20, `random_state=42` → huấn luyện 50,660 (742 có yêu cầu bồi thường) / kiểm tra 12,666 (185 có yêu cầu bồi thường). Được ghi theo số dòng trong `data/split.csv`.
- Đường cơ sở ("tất cả không có yêu cầu bồi thường"): độ chính xác kiểm tra 98,54%, độ phủ 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Lưu ý

Đây là ví dụ phục vụ giáo dục, không phải tư vấn về việc mua bảo hiểm, phí bảo hiểm hay bồi thường. Thẩm định và định phí bảo hiểm thực tế tuân theo quy định giám sát và tiêu chuẩn tính toán bảo hiểm. Việc sử dụng các đặc điểm gây bất lợi cho một nhóm nào đó (ví dụ giới tính, tuổi) có thể bị cấm hoặc hạn chế.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (перевод запланирован)

---
<a id="ko"></a>
# AI (искусственный интеллект) x Бизнес #1 Страхование_01_модель_классификации

Это интерактивное пособие по созданию модели классификации, которая по 63 326 записям о страховании путешествий из центра выплат страховой компании заранее отбирает клиентов, готовых подать заявление на выплату. Можно следовать, нажимая кнопки, и запускать тот же код в Google Colab. В шести частях: обработка пропусков и выбросов → сравнение пяти моделей → порог и стоимость → дерево правил, перенесённое из лучшей модели в условия → приложение для принятия решений.

- Текст: Ahn Sangsun (генеральный директор M-Robo)
- Лицензия: CC BY-NC 4.0 (код, текст, рисунки). Данные соответствуют условиям первоисточника.
- Публичный адрес: https://adminmrobo.github.io/ai-biz-insurtech-01/ (имя репозитория выбрал автор)

## Язык

| Язык | Папка | Статус |
|---|---|---|
| 한국어 | `/` | Оригинал |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Перевод в процессе (добавим за один раз после вставки рисунков персонажей) |

Выбирается в верхнем правом углу страницы. Выбор запоминается в браузере (`it1_lang`), а также можно добавить `?lang=xx` к адресу. Для языка, которого ещё нет, выводится уведомление, и остаётся корейская версия.

## Список эпизодов

| Эпизод | Файлы | Название | Тип |
|---|---|---|---|
| 1 | `1_claim_question.html` | Заявок всего 1,5%: ловушка точности | Разбор · контрольных вопросов 4 |
| 2 | `2_data_cleaning.html` | Не удаляем, а исправляем: пропуски и выбросы | Метод · контрольных вопросов 3 |
| 3 | `3_five_models.html` | Пять моделей, пять границ | Анимация · контрольных вопросов 4 · регламент |
| 4 | `4_threshold_lab.html` | Лаборатория порогов и стоимости | Лаборатория · контрольных вопросов 3 · практических заданий 4 |
| 5 | `5_surrogate_tree.html` | Дерево, имитирующее лучшую модель | Разбор · контрольных вопросов 4 |
| 6 | `6_judge_app.html` | Справочник становится решением: приложение-судья | Итоги · контрольных вопросов 4 · регламент |

Главная страница `index.html` · эталон для преподавателя `answers.html` (#a1 … #a6)

## Папка

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## данные

- **Реальные открытые учебные данные** (Travel Insurance, 63 326 строк × 11 столбцов). Источник: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Эта серия **не создаёт синтетических данных и не увеличивает данные аугментацией (SMOTE и т.п.).** Дисбаланс (заявки 1,46%) решается через `class_weight='balanced'` и порог.
- Столбцы: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (цель предсказания)
- Обработка (эпизод 2, `clean()` в `code/common.py`): пропуск Gender → Unknown · Duration ≤ 0 → 22 (медиана), > 731 → 731 · Age > 100 → 36 (медиана) · Net Sales в верхних/нижних 0,1% → −112 ~ 399,6 · Commission в верхних 0,1% → 186,71 · Destination: 10 стран с наибольшим числом + OTHER. Строки не удаляются.
- Разбиение: стратифицированно 80:20, `random_state=42` → обучение 50 660 (заявок 742) / тест 12 666 (заявок 185). Номера строк записаны в `data/split.csv`.
- Базовая линия («никто не подаёт заявку»): точность на тесте 98,54%, полнота 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Внимание

Учебный пример; не является советом по страхованию, страховым взносам или выплатам. Реальные страховые решения и расчёт взносов следуют правилам регулятора и актуарным стандартам. Использование признаков, невыгодных отдельным группам (например, пола или возраста), может быть запрещено или ограничено.

---

<a id="en"></a>

**[Korean](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (translation planned)

---
<a id="ko"></a>
# AI (Artificial Intelligence) x Business #1 Insurtech_01_Classification model

An interactive course that builds a classification model to identify, in advance, the customers likely to file an insurance claim, using 63,326 travel insurance records accumulated at an insurer's claims center. You follow along with button presses alone, and the same code runs as-is in Google Colab. It has six chapters: handling missing and outlying values → comparing five models → thresholds and costs → a surrogate model that moves the best model into conditional rules → a verdict app.

- Written by: Ahn Sangsun (CEO, M-Robo Inc.)
- License: CC BY-NC 4.0 (code, text, figures). The data follows the conditions of its original source.
- Public address: https://adminmrobo.github.io/ai-biz-insurtech-01/ (the repository name is chosen by the author)

## Language

| Language | Folder | Status |
|---|---|---|
| 한국어 | `/` | Original |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Translation planned (all at once after the character images are added) |

Choose from the language box at the top right of the page. The choice is remembered in the browser (`it1_lang`), and you can also add `?lang=xx` to the address. If you select a language version that does not exist yet, only a notice appears and you stay on the Korean version.

## Episode list

| Episode | Files | Title | Type |
|---|---|---|---|
| 1 | `1_claim_question.html` | Claims are only 1.5%: the trap of accuracy | Explanation type · 4 check questions |
| 2 | `2_data_cleaning.html` | Fix, don't delete: missing values and outliers | Method type · 3 check questions |
| 3 | `3_five_models.html` | Five models, five boundaries | Animation type · 4 check questions · guidelines |
| 4 | `4_threshold_lab.html` | Threshold & cost lab | Lab type · 3 check questions · 4 experiment tasks |
| 5 | `5_surrogate_tree.html` | The tree that imitates the best model | Explanation type · 4 check questions |
| 6 | `6_judge_app.html` | The rulebook is the judgment: claim judgment app | Summary type · 4 check questions · guidelines |

Home page `index.html` · instructor answers `answers.html` (#a1 … #a6)

## Folder

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## Data

- **Real, publicly available teaching data** (Travel Insurance, 63,326 rows × 11 columns). Source: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- This series **does not create synthetic data or augment the data (e.g., SMOTE).** The imbalance (1.46% claims) is handled with `class_weight='balanced'` and thresholds.
- Columns: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (the prediction target)
- Processing (Episode 2, `clean()` in `code/common.py`): Gender missing → Unknown · Duration ≤ 0 → 22 (median), > 731 → 731 · Age > 100 → 36 (median) · Net Sales top and bottom 0.1% → −112 to 399.6 · Commission top 0.1% → 186.71 · Destination top 10 countries + OTHER. No rows are deleted.
- Split: stratified 80:20, `random_state=42` → train 50,660 (742 claims) / test 12,666 (185 claims). Recorded per row number in `data/split.csv`.
- Baseline ("no claim for everyone"): test accuracy 98.54%, recall 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Caution

This is an educational example and not advice on buying insurance, insurance premiums, or claims. Actual insurance underwriting and premium setting follow supervisory regulations and actuarial standards. Using features that disadvantage specific groups (e.g., gender or age) may be prohibited or restricted.

---

<a id="zh"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (перевод запланирован)

---
<a id="ko"></a>
# AI（人工智能）x 商业 #1 保险科技_01_分类模型

这是一本交互式教材，用保险公司理赔中心积累的63,326条旅行保险投保记录，构建一个提前筛选出将会理赔的客户的分类模型。只需点按钮跟着做，同样的代码也能在 Google Colab 中原样运行。共六篇：缺失值·异常值处理 → 比较五个模型 → 阈值与成本 → 把最佳模型改写成条件语句的代理模型 → 判定应用。

- 撰文：撰文 · Ahn Sangsun（M-Robo 公司 CEO）
- 许可协议：CC BY-NC 4.0（代码、文字、图片）。数据遵循原始来源的条件。
- 公开地址：https://adminmrobo.github.io/ai-biz-insurtech-01/（仓库名由作者决定）

## 语言

| 语言 | 文件夹 | 状态 |
|---|---|---|
| 한국어 | `/` | 原文 |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | 翻译计划中（加入角色图片后一次完成） |

在页面右上角的语言框中选择。选择会记录在浏览器中（`it1_lang`），也可以在网址后加上 `?lang=xx`。选择尚未提供的语言版本时只会显示提示，并停留在韩文版。

## 集目录

| 集 | 文件 | 标题 | 类型 |
|---|---|---|---|
| 1 | `1_claim_question.html` | 索赔只占 1.5%：准确率的陷阱 | 讲解型 · 确认题 4 |
| 2 | `2_data_cleaning.html` | 不删，而是修正：缺失值与异常值 | 方法型 · 确认题 3 |
| 3 | `3_five_models.html` | 五个模型，五种边界 | 动画型 · 确认题 4 · 指南 |
| 4 | `4_threshold_lab.html` | 阈值与成本实验室 | 实验室型 · 确认题 3 · 实验作业 4 |
| 5 | `5_surrogate_tree.html` | 模仿最佳模型的决策树 | 讲解型 · 确认题 4 |
| 6 | `6_judge_app.html` | 标准即判定：索赔判定应用 | 总结型 · 确认题 4 · 指南 |

首页 `index.html` · 教育者答案 `answers.html`（#a1 … #a6）

## 文件夹

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## 数据

- 这是**真实的公开学习用数据**（Travel Insurance，63,326行 × 11列）。原始来源：https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- 本系列**不生成虚拟数据，也不做数据增强（如 SMOTE）**。不平衡（索赔 1.46%）通过 `class_weight='balanced'` 和阈值来处理。
- 列：Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim（预测目标）
- 处理（第 2 集，`code/common.py` 中的 `clean()`）：Gender 缺失 → Unknown · Duration ≤ 0 → 22（中位数），> 731 → 731 · Age > 100 → 36（中位数） · Net Sales 上下 0.1% → −112 ~ 399.6 · Commission 上 0.1% → 186.71 · Destination 取前 10 个国家 + OTHER。不删除任何行。
- 划分：分层 80:20，`random_state=42` → 学习 50,660（索赔 742）/ 测试 12,666（索赔 185）。按行号记录在 `data/split.csv` 中。
- 基准线（“全部回答无索赔”）：测试准确率 98.54%，召回率 0%。
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## 注意

这是教学用示例，不构成关于投保、保费或理赔的建议。实际的保险审核与保费计算遵循监管规定和精算标准。使用会对特定群体不利的特征（例如性别、年龄）可能被禁止或受到限制。

---

<a id="ja"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (перевод запланирован)

---
<a id="ko"></a>
# AI（人工知能）× ビジネス #1 インシュアテック_01_分類モデル

保険会社の保険金センターに蓄積された旅行者保険の加入記録63,326件を使い、保険金を請求する顧客を事前に見分ける分類モデルを作るインタラクティブ教材です。ボタンを押すだけで追え、同じコードをGoogle Colabでそのまま実行できます。欠損値・外れ値の処理 → モデル五つの比較 → 閾値とコスト → 最良モデルを条件文に移す代理モデル → 判定アプリまで六話です。

- 文: 文 · Ahn Sangsun（株式会社M-Robo 代表）
- ライセンス: CC BY-NC 4.0（コード・文・図）。データは原出典の条件に従います。
- 公開アドレス: https://adminmrobo.github.io/ai-biz-insurtech-01/（リポジトリ名は作者が決めたもの）

## 言語

| 言語 | フォルダ | 状態 |
|---|---|---|
| 한국어 | `/` | 原本 |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | 翻訳予定（キャラクターの絵を入れた後にまとめて） |

ページ右上の言語ボックスで選びます。選択はブラウザに記憶され（`it1_lang`）、アドレスに `?lang=xx` を付けることもできます。まだない言語版を選ぶと案内が出て、韓国語版に留まります。

## 話の一覧

| 話 | ファイル | タイトル | 種類 |
|---|---|---|---|
| 1 | `1_claim_question.html` | 請求は1.5%：正解率の罠 | 解説型 · 確認問題4 |
| 2 | `2_data_cleaning.html` | 消さずに直す：欠損値と外れ値 | 方法型 · 確認問題3 |
| 3 | `3_five_models.html` | モデル五つ、境界五つ | アニメーション型 · 確認問題4 · ガイドライン |
| 4 | `4_threshold_lab.html` | 閾値とコストの実験室 | 実験室型 · 確認問題3 · 実験課題4 |
| 5 | `5_surrogate_tree.html` | 最良モデルをまねる木 | 解説型 · 確認問題4 |
| 6 | `6_judge_app.html` | 基準書がそのまま判定：請求判定アプリ | まとめ型 · 確認問題4 · ガイドライン |

トップ画面 `index.html` · 教育者用の正解 `answers.html`（#a1 … #a6）

## フォルダ

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## データ

- **実際に公開されている学習用データ**です（Travel Insurance、63,326行 × 11列）。原本: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- このシリーズは**仮想データを作ったり、データを水増し（SMOTEなど）したりはしません。** 不均衡（請求1.46%）は `class_weight='balanced'` と閾値で扱います。
- 列: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim（当てる対象）
- 処理（2話、`code/common.py` の `clean()`）: Gender欠損 → Unknown · Duration ≤ 0 → 22（中央値）、> 731 → 731 · Age > 100 → 36（中央値） · Net Sales 上下位0.1% → −112 〜 399.6 · Commission 上位0.1% → 186.71 · Destination 上位10か国 + OTHER。行は削除しません。
- 分け方: 層化80:20、`random_state=42` → 学習 50,660（請求742）/ 試験 12,666（請求185）。`data/split.csv` に行番号ごとに記録。
- 基準線（「すべて請求なし」）: 試験の正解率98.54%、再現率0%。
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## 注意

教育用の例であり、保険加入・保険料・保険金についての助言ではありません。実際の保険審査と保険料算定は監督規定と数理基準に従います。特定の集団に不利な特徴（例：性別・年齢）の利用は、禁止または制限される場合があります。

---

<a id="uz"></a>

**[Koreyscha](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (tarjima kutilmoqda)

---
<a id="ko"></a>
# AI(sun'iy intellekt) x Biznes #1 Insurtech_01_tasnif modeli

Sug'urta kompaniyasining zarar boshqarmasida to'plangan 63,326 ta sayohat sug'urtasi yozuvi asosida, sug'urta puli da'vo qiladigan mijozlarni oldindan ajratadigan tasniflash modelini yaratadigan interaktiv qo'llanma. Tugmalar bosib kuzatasiz, xuddi shu kodni Google Colab'da to'g'ridan-to'g'ri ishga tushirishingiz mumkin. Yetishmayotgan qiymatlar va chetga chiqqan qiymatlarni hal qilish → beshta modelni solishtirish → chegara va xarajat → eng yaxshi modelni shartli operatorlarga o'tkazadigan vakil model → hukm ilovasi — jami olti qism.

- Matn: Ahn Sangsun (M-Robo kompaniyasi rahbari)
- Litsenziya: CC BY-NC 4.0 (kod, matn, rasmlar). Maʼlumot asl manba shartlariga boʻysunadi.
- Ochiq manzil: https://adminmrobo.github.io/ai-biz-insurtech-01/ (omborning nomini muallif belgilagan)

## Til

| Til | Jild | Holat |
|---|---|---|
| 한국어 | `/` | Asl |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Tarjima kutilmoqda (xarakter rasmlari qoʻyilgach, bir vaqtda) |

Sahifaning oʻng yuqorisidagi til qutisidan tanlang. Tanlov brauzerda saqlanadi (`it1_lang`), manzilga `?lang=xx` qoʻshsa ham boʻladi. Hali tayyor boʻlmagan til tanlansa, faqat xabar chiqadi va koreyscha versiyada qolinadi.

## Boblar roʻyxati

| Bob | Fayllar | Sarlavha | Turi |
|---|---|---|---|
| 1 | `1_claim_question.html` | Da'vo 1.5%: aniqlik tuzogʻi | Tushuntirish · tekshiruv savollari 4 |
| 2 | `2_data_cleaning.html` | Oʻchirmang, tuzating: boʻsh qiymatlar va chetga chiquvchilar | Usul · tekshiruv savollari 3 |
| 3 | `3_five_models.html` | Besh model, besh chegara | Animatsiya · tekshiruv savollari 4 · qoʻllanma |
| 4 | `4_threshold_lab.html` | Chegara va xarajat laboratoriyasi | Laboratoriya · tekshiruv savollari 3 · tajriba vazifalari 4 |
| 5 | `5_surrogate_tree.html` | Eng yaxshi modelga taqlid qiluvchi daraxt | Tushuntirish · tekshiruv savollari 4 |
| 6 | `6_judge_app.html` | Qo‘llanma hukm: da’vo hukm ilovasi | Yakun · tekshiruv savollari 4 · qoʻllanma |

Bosh sahifa `index.html` · oʻqituvchi uchun javoblar `answers.html` (#a1 … #a6)

## Jild

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## Maʼlumot

- Bu **haqiqiy, ochiq o'quv ma'lumotlari** (Travel Insurance, 63,326 qator × 11 ustun). Manba: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Bu seriya **sun'iy maʼlumot yaratmaydi va maʼlumotni koʻpaytirmaydi (SMOTE va boshqalar yoʻq).** Nomutanosiblik (da'vo 1.46%) `class_weight='balanced'` va chegara orqali hal qilinadi.
- Ustunlar: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (bashorat qilinadigan)
- Qayta ishlash (2-bob, `code/common.py`dagi `clean()`): Gender boʻsh → Unknown · Duration ≤ 0 → 22 (mediana), > 731 → 731 · Age > 100 → 36 (mediana) · Net Sales eng yuqori/quyi 0.1% → −112 ~ 399.6 · Commission eng yuqori 0.1% → 186.71 · Destination eng yuqori 10 mamlakat + OTHER. Qatorlar oʻchirilmaydi.
- Boʻlinish: qatlamli 80:20, `random_state=42` → oʻquv 50,660 (da'vo 742) / sinov 12,666 (da'vo 185). Har bir qator raqami `data/split.csv`da qayd etilgan.
- Bazaviy chiziq (“hammasi da'vo yoʻq”): sinov aniqligi 98.54%, eslab qolish 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Ogohlantirish

Bu taʼlim uchun misol boʻlib, sugʻurta olish, sugʻurta haqi yoki tovon boʻyicha maslahat emas. Haqiqiy sugʻurta tekshiruvi va sugʻurta haqini hisoblash nazorat qoidalari va aktuar mezonlariga amal qiladi. Muayyan guruhga zarar yetkazuvchi xususiyatlardan (masalan, jins yoki yosh) foydalanish taqiqlanishi yoki cheklanishi mumkin.

---

<a id="ru"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (перевод запланирован)

---
<a id="ko"></a>
# AI (искусственный интеллект) x Бизнес #1 Страхование_01_модель_классификации

Это интерактивное пособие по созданию модели классификации, которая по 63 326 записям о страховании путешествий из центра выплат страховой компании заранее отбирает клиентов, готовых подать заявление на выплату. Можно следовать, нажимая кнопки, и запускать тот же код в Google Colab. В шести частях: обработка пропусков и выбросов → сравнение пяти моделей → порог и стоимость → дерево правил, перенесённое из лучшей модели в условия → приложение для принятия решений.

- Текст: Ahn Sangsun (генеральный директор M-Robo)
- Лицензия: CC BY-NC 4.0 (код, текст, рисунки). Данные соответствуют условиям первоисточника.
- Публичный адрес: https://adminmrobo.github.io/ai-biz-insurtech-01/ (имя репозитория выбрал автор)

## Язык

| Язык | Папка | Статус |
|---|---|---|
| 한국어 | `/` | Оригинал |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Перевод в процессе (добавим за один раз после вставки рисунков персонажей) |

Выбирается в верхнем правом углу страницы. Выбор запоминается в браузере (`it1_lang`), а также можно добавить `?lang=xx` к адресу. Для языка, которого ещё нет, выводится уведомление, и остаётся корейская версия.

## Список эпизодов

| Эпизод | Файлы | Название | Тип |
|---|---|---|---|
| 1 | `1_claim_question.html` | Заявок всего 1,5%: ловушка точности | Разбор · контрольных вопросов 4 |
| 2 | `2_data_cleaning.html` | Не удаляем, а исправляем: пропуски и выбросы | Метод · контрольных вопросов 3 |
| 3 | `3_five_models.html` | Пять моделей, пять границ | Анимация · контрольных вопросов 4 · регламент |
| 4 | `4_threshold_lab.html` | Лаборатория порогов и стоимости | Лаборатория · контрольных вопросов 3 · практических заданий 4 |
| 5 | `5_surrogate_tree.html` | Дерево, имитирующее лучшую модель | Разбор · контрольных вопросов 4 |
| 6 | `6_judge_app.html` | Справочник становится решением: приложение-судья | Итоги · контрольных вопросов 4 · регламент |

Главная страница `index.html` · эталон для преподавателя `answers.html` (#a1 … #a6)

## Папка

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## данные

- **Реальные открытые учебные данные** (Travel Insurance, 63 326 строк × 11 столбцов). Источник: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Эта серия **не создаёт синтетических данных и не увеличивает данные аугментацией (SMOTE и т.п.).** Дисбаланс (заявки 1,46%) решается через `class_weight='balanced'` и порог.
- Столбцы: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (цель предсказания)
- Обработка (эпизод 2, `clean()` в `code/common.py`): пропуск Gender → Unknown · Duration ≤ 0 → 22 (медиана), > 731 → 731 · Age > 100 → 36 (медиана) · Net Sales в верхних/нижних 0,1% → −112 ~ 399,6 · Commission в верхних 0,1% → 186,71 · Destination: 10 стран с наибольшим числом + OTHER. Строки не удаляются.
- Разбиение: стратифицированно 80:20, `random_state=42` → обучение 50 660 (заявок 742) / тест 12 666 (заявок 185). Номера строк записаны в `data/split.csv`.
- Базовая линия («никто не подаёт заявку»): точность на тесте 98,54%, полнота 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Внимание

Учебный пример; не является советом по страхованию, страховым взносам или выплатам. Реальные страховые решения и расчёт взносов следуют правилам регулятора и актуарным стандартам. Использование признаков, невыгодных отдельным группам (например, пола или возраста), может быть запрещено или ограничено.

---

<a id="vi"></a>

**[Tiếng Hàn](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (dự kiến dịch)

---
<a id="ko"></a>
# AI (Trí tuệ nhân tạo) x Kinh doanh #1 Insurtech_01_Mô hình phân loại

Đây là giáo trình tương tác xây dựng mô hình phân loại để dự đoán trước khách hàng sẽ yêu cầu bồi thường, dựa trên 63.326 hồ sơ đăng ký bảo hiểm du lịch tích lũy tại trung tâm bồi thường của công ty bảo hiểm. Chỉ cần bấm nút để làm theo, và có thể chạy nguyên mã đó trên Google Colab. Gồm sáu tập: xử lý giá trị thiếu và ngoại lai → so sánh năm mô hình → ngưỡng và chi phí → mô hình thay thế chuyển mô hình tốt nhất thành câu lệnh điều kiện → ứng dụng phán quyết.

- Viết bởi: Ahn Sangsun (Giám đốc điều hành M-Robo)
- Giấy phép: CC BY-NC 4.0 (mã, bài viết, hình). Dữ liệu tuân theo điều kiện của nguồn gốc.
- Địa chỉ công khai: https://adminmrobo.github.io/ai-biz-insurtech-01/ (tên kho lưu trữ do tác giả quyết định)

## Ngôn ngữ

| Ngôn ngữ | Thư mục | Trạng thái |
|---|---|---|
| 한국어 | `/` | Bản gốc |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Dự kiến dịch (sẽ dịch một lượt sau khi thêm hình nhân vật) |

Chọn ở hộp ngôn ngữ phía trên bên phải trang. Lựa chọn được ghi nhớ trong trình duyệt (`it1_lang`), cũng có thể thêm `?lang=xx` vào địa chỉ. Với bản ngôn ngữ chưa có, khi chọn chỉ hiện thông báo và vẫn ở bản tiếng Hàn.

## Danh sách tập

| Tập | Tệp | Tiêu đề | Loại |
|---|---|---|---|
| 1 | `1_claim_question.html` | Yêu cầu bồi thường chỉ 1,5%: cạm bẫy của độ chính xác | Dạng giải thích · 4 câu hỏi kiểm tra |
| 2 | `2_data_cleaning.html` | Đừng xóa, hãy sửa: giá trị thiếu và ngoại lai | Dạng phương pháp · 3 câu hỏi kiểm tra |
| 3 | `3_five_models.html` | Năm mô hình, năm ranh giới | Dạng hoạt hình · 4 câu hỏi kiểm tra · Hướng dẫn |
| 4 | `4_threshold_lab.html` | Phòng thí nghiệm ngưỡng và chi phí | Dạng phòng thí nghiệm · 3 câu hỏi kiểm tra · 4 bài thực hành |
| 5 | `5_surrogate_tree.html` | Cái cây bắt chước mô hình tốt nhất | Dạng giải thích · 4 câu hỏi kiểm tra |
| 6 | `6_judge_app.html` | Hướng dẫn chính là phán quyết: ứng dụng phán quyết bồi thường | Dạng tổng kết · 4 câu hỏi kiểm tra · Hướng dẫn |

Trang đầu `index.html` · Đáp án cho giảng viên `answers.html` (#a1 … #a6)

## Thư mục

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## Dữ liệu

- **Dữ liệu thực công khai dùng cho học tập** (Travel Insurance, 63.326 dòng × 11 cột). Nguồn gốc: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Loạt bài này **không tạo dữ liệu giả và không tăng cường dữ liệu (SMOTE v.v.).** Sự mất cân bằng (bồi thường 1,46%) được xử lý bằng `class_weight='balanced'` và ngưỡng.
- Cột: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (đối tượng dự đoán)
- Xử lý (tập 2, `clean()` trong `code/common.py`): Gender thiếu → Unknown · Duration ≤ 0 → 22 (trung vị), > 731 → 731 · Age > 100 → 36 (trung vị) · Net Sales top/bottom 0,1% → −112 ~ 399,6 · Commission top 0,1% → 186,71 · Destination top 10 nước + OTHER. Không xóa dòng nào.
- Chia dữ liệu: phân tầng 80:20, `random_state=42` → huấn luyện 50,660 (742 có yêu cầu bồi thường) / kiểm tra 12,666 (185 có yêu cầu bồi thường). Được ghi theo số dòng trong `data/split.csv`.
- Đường cơ sở ("tất cả không có yêu cầu bồi thường"): độ chính xác kiểm tra 98,54%, độ phủ 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Lưu ý

Đây là ví dụ phục vụ giáo dục, không phải tư vấn về việc mua bảo hiểm, phí bảo hiểm hay bồi thường. Thẩm định và định phí bảo hiểm thực tế tuân theo quy định giám sát và tiêu chuẩn tính toán bảo hiểm. Việc sử dụng các đặc điểm gây bất lợi cho một nhóm nào đó (ví dụ giới tính, tuổi) có thể bị cấm hoặc hạn chế.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[Tiếng Hàn](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (dự kiến dịch)

---
<a id="ko"></a>
# AI (Trí tuệ nhân tạo) x Kinh doanh #1 Insurtech_01_Mô hình phân loại

Đây là giáo trình tương tác xây dựng mô hình phân loại để dự đoán trước khách hàng sẽ yêu cầu bồi thường, dựa trên 63.326 hồ sơ đăng ký bảo hiểm du lịch tích lũy tại trung tâm bồi thường của công ty bảo hiểm. Chỉ cần bấm nút để làm theo, và có thể chạy nguyên mã đó trên Google Colab. Gồm sáu tập: xử lý giá trị thiếu và ngoại lai → so sánh năm mô hình → ngưỡng và chi phí → mô hình thay thế chuyển mô hình tốt nhất thành câu lệnh điều kiện → ứng dụng phán quyết.

- Viết bởi: Ahn Sangsun (Giám đốc điều hành M-Robo)
- Giấy phép: CC BY-NC 4.0 (mã, bài viết, hình). Dữ liệu tuân theo điều kiện của nguồn gốc.
- Địa chỉ công khai: https://adminmrobo.github.io/ai-biz-insurtech-01/ (tên kho lưu trữ do tác giả quyết định)

## Ngôn ngữ

| Ngôn ngữ | Thư mục | Trạng thái |
|---|---|---|
| 한국어 | `/` | Bản gốc |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Dự kiến dịch (sẽ dịch một lượt sau khi thêm hình nhân vật) |

Chọn ở hộp ngôn ngữ phía trên bên phải trang. Lựa chọn được ghi nhớ trong trình duyệt (`it1_lang`), cũng có thể thêm `?lang=xx` vào địa chỉ. Với bản ngôn ngữ chưa có, khi chọn chỉ hiện thông báo và vẫn ở bản tiếng Hàn.

## Danh sách tập

| Tập | Tệp | Tiêu đề | Loại |
|---|---|---|---|
| 1 | `1_claim_question.html` | Yêu cầu bồi thường chỉ 1,5%: cạm bẫy của độ chính xác | Dạng giải thích · 4 câu hỏi kiểm tra |
| 2 | `2_data_cleaning.html` | Đừng xóa, hãy sửa: giá trị thiếu và ngoại lai | Dạng phương pháp · 3 câu hỏi kiểm tra |
| 3 | `3_five_models.html` | Năm mô hình, năm ranh giới | Dạng hoạt hình · 4 câu hỏi kiểm tra · Hướng dẫn |
| 4 | `4_threshold_lab.html` | Phòng thí nghiệm ngưỡng và chi phí | Dạng phòng thí nghiệm · 3 câu hỏi kiểm tra · 4 bài thực hành |
| 5 | `5_surrogate_tree.html` | Cái cây bắt chước mô hình tốt nhất | Dạng giải thích · 4 câu hỏi kiểm tra |
| 6 | `6_judge_app.html` | Hướng dẫn chính là phán quyết: ứng dụng phán quyết bồi thường | Dạng tổng kết · 4 câu hỏi kiểm tra · Hướng dẫn |

Trang đầu `index.html` · Đáp án cho giảng viên `answers.html` (#a1 … #a6)

## Thư mục

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## Dữ liệu

- **Dữ liệu thực công khai dùng cho học tập** (Travel Insurance, 63.326 dòng × 11 cột). Nguồn gốc: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Loạt bài này **không tạo dữ liệu giả và không tăng cường dữ liệu (SMOTE v.v.).** Sự mất cân bằng (bồi thường 1,46%) được xử lý bằng `class_weight='balanced'` và ngưỡng.
- Cột: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (đối tượng dự đoán)
- Xử lý (tập 2, `clean()` trong `code/common.py`): Gender thiếu → Unknown · Duration ≤ 0 → 22 (trung vị), > 731 → 731 · Age > 100 → 36 (trung vị) · Net Sales top/bottom 0,1% → −112 ~ 399,6 · Commission top 0,1% → 186,71 · Destination top 10 nước + OTHER. Không xóa dòng nào.
- Chia dữ liệu: phân tầng 80:20, `random_state=42` → huấn luyện 50,660 (742 có yêu cầu bồi thường) / kiểm tra 12,666 (185 có yêu cầu bồi thường). Được ghi theo số dòng trong `data/split.csv`.
- Đường cơ sở ("tất cả không có yêu cầu bồi thường"): độ chính xác kiểm tra 98,54%, độ phủ 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Lưu ý

Đây là ví dụ phục vụ giáo dục, không phải tư vấn về việc mua bảo hiểm, phí bảo hiểm hay bồi thường. Thẩm định và định phí bảo hiểm thực tế tuân theo quy định giám sát và tiêu chuẩn tính toán bảo hiểm. Việc sử dụng các đặc điểm gây bất lợi cho một nhóm nào đó (ví dụ giới tính, tuổi) có thể bị cấm hoặc hạn chế.

---

<a id="en"></a>

**[Korean](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (translation planned)

---
<a id="ko"></a>
# AI (Artificial Intelligence) x Business #1 Insurtech_01_Classification model

An interactive course that builds a classification model to identify, in advance, the customers likely to file an insurance claim, using 63,326 travel insurance records accumulated at an insurer's claims center. You follow along with button presses alone, and the same code runs as-is in Google Colab. It has six chapters: handling missing and outlying values → comparing five models → thresholds and costs → a surrogate model that moves the best model into conditional rules → a verdict app.

- Written by: Ahn Sangsun (CEO, M-Robo Inc.)
- License: CC BY-NC 4.0 (code, text, figures). The data follows the conditions of its original source.
- Public address: https://adminmrobo.github.io/ai-biz-insurtech-01/ (the repository name is chosen by the author)

## Language

| Language | Folder | Status |
|---|---|---|
| 한국어 | `/` | Original |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Translation planned (all at once after the character images are added) |

Choose from the language box at the top right of the page. The choice is remembered in the browser (`it1_lang`), and you can also add `?lang=xx` to the address. If you select a language version that does not exist yet, only a notice appears and you stay on the Korean version.

## Episode list

| Episode | Files | Title | Type |
|---|---|---|---|
| 1 | `1_claim_question.html` | Claims are only 1.5%: the trap of accuracy | Explanation type · 4 check questions |
| 2 | `2_data_cleaning.html` | Fix, don't delete: missing values and outliers | Method type · 3 check questions |
| 3 | `3_five_models.html` | Five models, five boundaries | Animation type · 4 check questions · guidelines |
| 4 | `4_threshold_lab.html` | Threshold & cost lab | Lab type · 3 check questions · 4 experiment tasks |
| 5 | `5_surrogate_tree.html` | The tree that imitates the best model | Explanation type · 4 check questions |
| 6 | `6_judge_app.html` | The rulebook is the judgment: claim judgment app | Summary type · 4 check questions · guidelines |

Home page `index.html` · instructor answers `answers.html` (#a1 … #a6)

## Folder

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## Data

- **Real, publicly available teaching data** (Travel Insurance, 63,326 rows × 11 columns). Source: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- This series **does not create synthetic data or augment the data (e.g., SMOTE).** The imbalance (1.46% claims) is handled with `class_weight='balanced'` and thresholds.
- Columns: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (the prediction target)
- Processing (Episode 2, `clean()` in `code/common.py`): Gender missing → Unknown · Duration ≤ 0 → 22 (median), > 731 → 731 · Age > 100 → 36 (median) · Net Sales top and bottom 0.1% → −112 to 399.6 · Commission top 0.1% → 186.71 · Destination top 10 countries + OTHER. No rows are deleted.
- Split: stratified 80:20, `random_state=42` → train 50,660 (742 claims) / test 12,666 (185 claims). Recorded per row number in `data/split.csv`.
- Baseline ("no claim for everyone"): test accuracy 98.54%, recall 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Caution

This is an educational example and not advice on buying insurance, insurance premiums, or claims. Actual insurance underwriting and premium setting follow supervisory regulations and actuarial standards. Using features that disadvantage specific groups (e.g., gender or age) may be prohibited or restricted.

---

<a id="zh"></a>

**[Tiếng Hàn](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (dự kiến dịch)

---
<a id="ko"></a>
# AI（人工智能）x 商业 #1 保险科技_01_分类模型

这是一本交互式教材，用保险公司理赔中心积累的63,326条旅行保险投保记录，构建一个提前筛选出将会理赔的客户的分类模型。只需点按钮跟着做，同样的代码也能在 Google Colab 中原样运行。共六篇：缺失值·异常值处理 → 比较五个模型 → 阈值与成本 → 把最佳模型改写成条件语句的代理模型 → 判定应用。

- 撰文：撰文 · Ahn Sangsun（M-Robo 公司 CEO）
- 许可协议：CC BY-NC 4.0（代码、文字、图片）。数据遵循原始来源的条件。
- 公开地址：https://adminmrobo.github.io/ai-biz-insurtech-01/（仓库名由作者决定）

## 语言

| 语言 | 文件夹 | 状态 |
|---|---|---|
| 한국어 | `/` | 原文 |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | 翻译计划中（加入角色图片后一次完成） |

在页面右上角的语言框中选择。选择会记录在浏览器中（`it1_lang`），也可以在网址后加上 `?lang=xx`。选择尚未提供的语言版本时只会显示提示，并停留在韩文版。

## 集目录

| 集 | 文件 | 标题 | 类型 |
|---|---|---|---|
| 1 | `1_claim_question.html` | 索赔只占 1.5%：准确率的陷阱 | 讲解型 · 确认题 4 |
| 2 | `2_data_cleaning.html` | 不删，而是修正：缺失值与异常值 | 方法型 · 确认题 3 |
| 3 | `3_five_models.html` | 五个模型，五种边界 | 动画型 · 确认题 4 · 指南 |
| 4 | `4_threshold_lab.html` | 阈值与成本实验室 | 实验室型 · 确认题 3 · 实验作业 4 |
| 5 | `5_surrogate_tree.html` | 模仿最佳模型的决策树 | 讲解型 · 确认题 4 |
| 6 | `6_judge_app.html` | 标准即判定：索赔判定应用 | 总结型 · 确认题 4 · 指南 |

首页 `index.html` · 教育者答案 `answers.html`（#a1 … #a6）

## 文件夹

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## 数据

- 这是**真实的公开学习用数据**（Travel Insurance，63,326行 × 11列）。原始来源：https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- 本系列**不生成虚拟数据，也不做数据增强（如 SMOTE）**。不平衡（索赔 1.46%）通过 `class_weight='balanced'` 和阈值来处理。
- 列：Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim（预测目标）
- 处理（第 2 集，`code/common.py` 中的 `clean()`）：Gender 缺失 → Unknown · Duration ≤ 0 → 22（中位数），> 731 → 731 · Age > 100 → 36（中位数） · Net Sales 上下 0.1% → −112 ~ 399.6 · Commission 上 0.1% → 186.71 · Destination 取前 10 个国家 + OTHER。不删除任何行。
- 划分：分层 80:20，`random_state=42` → 学习 50,660（索赔 742）/ 测试 12,666（索赔 185）。按行号记录在 `data/split.csv` 中。
- 基准线（“全部回答无索赔”）：测试准确率 98.54%，召回率 0%。
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## 注意

这是教学用示例，不构成关于投保、保费或理赔的建议。实际的保险审核与保费计算遵循监管规定和精算标准。使用会对特定群体不利的特征（例如性别、年龄）可能被禁止或受到限制。

---

<a id="ja"></a>

**[Tiếng Hàn](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (dự kiến dịch)

---
<a id="ko"></a>
# AI（人工知能）× ビジネス #1 インシュアテック_01_分類モデル

保険会社の保険金センターに蓄積された旅行者保険の加入記録63,326件を使い、保険金を請求する顧客を事前に見分ける分類モデルを作るインタラクティブ教材です。ボタンを押すだけで追え、同じコードをGoogle Colabでそのまま実行できます。欠損値・外れ値の処理 → モデル五つの比較 → 閾値とコスト → 最良モデルを条件文に移す代理モデル → 判定アプリまで六話です。

- 文: 文 · Ahn Sangsun（株式会社M-Robo 代表）
- ライセンス: CC BY-NC 4.0（コード・文・図）。データは原出典の条件に従います。
- 公開アドレス: https://adminmrobo.github.io/ai-biz-insurtech-01/（リポジトリ名は作者が決めたもの）

## 言語

| 言語 | フォルダ | 状態 |
|---|---|---|
| 한국어 | `/` | 原本 |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | 翻訳予定（キャラクターの絵を入れた後にまとめて） |

ページ右上の言語ボックスで選びます。選択はブラウザに記憶され（`it1_lang`）、アドレスに `?lang=xx` を付けることもできます。まだない言語版を選ぶと案内が出て、韓国語版に留まります。

## 話の一覧

| 話 | ファイル | タイトル | 種類 |
|---|---|---|---|
| 1 | `1_claim_question.html` | 請求は1.5%：正解率の罠 | 解説型 · 確認問題4 |
| 2 | `2_data_cleaning.html` | 消さずに直す：欠損値と外れ値 | 方法型 · 確認問題3 |
| 3 | `3_five_models.html` | モデル五つ、境界五つ | アニメーション型 · 確認問題4 · ガイドライン |
| 4 | `4_threshold_lab.html` | 閾値とコストの実験室 | 実験室型 · 確認問題3 · 実験課題4 |
| 5 | `5_surrogate_tree.html` | 最良モデルをまねる木 | 解説型 · 確認問題4 |
| 6 | `6_judge_app.html` | 基準書がそのまま判定：請求判定アプリ | まとめ型 · 確認問題4 · ガイドライン |

トップ画面 `index.html` · 教育者用の正解 `answers.html`（#a1 … #a6）

## フォルダ

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## データ

- **実際に公開されている学習用データ**です（Travel Insurance、63,326行 × 11列）。原本: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- このシリーズは**仮想データを作ったり、データを水増し（SMOTEなど）したりはしません。** 不均衡（請求1.46%）は `class_weight='balanced'` と閾値で扱います。
- 列: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim（当てる対象）
- 処理（2話、`code/common.py` の `clean()`）: Gender欠損 → Unknown · Duration ≤ 0 → 22（中央値）、> 731 → 731 · Age > 100 → 36（中央値） · Net Sales 上下位0.1% → −112 〜 399.6 · Commission 上位0.1% → 186.71 · Destination 上位10か国 + OTHER。行は削除しません。
- 分け方: 層化80:20、`random_state=42` → 学習 50,660（請求742）/ 試験 12,666（請求185）。`data/split.csv` に行番号ごとに記録。
- 基準線（「すべて請求なし」）: 試験の正解率98.54%、再現率0%。
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## 注意

教育用の例であり、保険加入・保険料・保険金についての助言ではありません。実際の保険審査と保険料算定は監督規定と数理基準に従います。特定の集団に不利な特徴（例：性別・年齢）の利用は、禁止または制限される場合があります。

---

<a id="uz"></a>

**[Koreyscha](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (tarjima kutilmoqda)

---
<a id="ko"></a>
# AI(sun'iy intellekt) x Biznes #1 Insurtech_01_tasnif modeli

Sug'urta kompaniyasining zarar boshqarmasida to'plangan 63,326 ta sayohat sug'urtasi yozuvi asosida, sug'urta puli da'vo qiladigan mijozlarni oldindan ajratadigan tasniflash modelini yaratadigan interaktiv qo'llanma. Tugmalar bosib kuzatasiz, xuddi shu kodni Google Colab'da to'g'ridan-to'g'ri ishga tushirishingiz mumkin. Yetishmayotgan qiymatlar va chetga chiqqan qiymatlarni hal qilish → beshta modelni solishtirish → chegara va xarajat → eng yaxshi modelni shartli operatorlarga o'tkazadigan vakil model → hukm ilovasi — jami olti qism.

- Matn: Ahn Sangsun (M-Robo kompaniyasi rahbari)
- Litsenziya: CC BY-NC 4.0 (kod, matn, rasmlar). Maʼlumot asl manba shartlariga boʻysunadi.
- Ochiq manzil: https://adminmrobo.github.io/ai-biz-insurtech-01/ (omborning nomini muallif belgilagan)

## Til

| Til | Jild | Holat |
|---|---|---|
| 한국어 | `/` | Asl |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Tarjima kutilmoqda (xarakter rasmlari qoʻyilgach, bir vaqtda) |

Sahifaning oʻng yuqorisidagi til qutisidan tanlang. Tanlov brauzerda saqlanadi (`it1_lang`), manzilga `?lang=xx` qoʻshsa ham boʻladi. Hali tayyor boʻlmagan til tanlansa, faqat xabar chiqadi va koreyscha versiyada qolinadi.

## Boblar roʻyxati

| Bob | Fayllar | Sarlavha | Turi |
|---|---|---|---|
| 1 | `1_claim_question.html` | Da'vo 1.5%: aniqlik tuzogʻi | Tushuntirish · tekshiruv savollari 4 |
| 2 | `2_data_cleaning.html` | Oʻchirmang, tuzating: boʻsh qiymatlar va chetga chiquvchilar | Usul · tekshiruv savollari 3 |
| 3 | `3_five_models.html` | Besh model, besh chegara | Animatsiya · tekshiruv savollari 4 · qoʻllanma |
| 4 | `4_threshold_lab.html` | Chegara va xarajat laboratoriyasi | Laboratoriya · tekshiruv savollari 3 · tajriba vazifalari 4 |
| 5 | `5_surrogate_tree.html` | Eng yaxshi modelga taqlid qiluvchi daraxt | Tushuntirish · tekshiruv savollari 4 |
| 6 | `6_judge_app.html` | Qo‘llanma hukm: da’vo hukm ilovasi | Yakun · tekshiruv savollari 4 · qoʻllanma |

Bosh sahifa `index.html` · oʻqituvchi uchun javoblar `answers.html` (#a1 … #a6)

## Jild

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## Maʼlumot

- Bu **haqiqiy, ochiq o'quv ma'lumotlari** (Travel Insurance, 63,326 qator × 11 ustun). Manba: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Bu seriya **sun'iy maʼlumot yaratmaydi va maʼlumotni koʻpaytirmaydi (SMOTE va boshqalar yoʻq).** Nomutanosiblik (da'vo 1.46%) `class_weight='balanced'` va chegara orqali hal qilinadi.
- Ustunlar: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (bashorat qilinadigan)
- Qayta ishlash (2-bob, `code/common.py`dagi `clean()`): Gender boʻsh → Unknown · Duration ≤ 0 → 22 (mediana), > 731 → 731 · Age > 100 → 36 (mediana) · Net Sales eng yuqori/quyi 0.1% → −112 ~ 399.6 · Commission eng yuqori 0.1% → 186.71 · Destination eng yuqori 10 mamlakat + OTHER. Qatorlar oʻchirilmaydi.
- Boʻlinish: qatlamli 80:20, `random_state=42` → oʻquv 50,660 (da'vo 742) / sinov 12,666 (da'vo 185). Har bir qator raqami `data/split.csv`da qayd etilgan.
- Bazaviy chiziq (“hammasi da'vo yoʻq”): sinov aniqligi 98.54%, eslab qolish 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Ogohlantirish

Bu taʼlim uchun misol boʻlib, sugʻurta olish, sugʻurta haqi yoki tovon boʻyicha maslahat emas. Haqiqiy sugʻurta tekshiruvi va sugʻurta haqini hisoblash nazorat qoidalari va aktuar mezonlariga amal qiladi. Muayyan guruhga zarar yetkazuvchi xususiyatlardan (masalan, jins yoki yosh) foydalanish taqiqlanishi yoki cheklanishi mumkin.

---

<a id="ru"></a>

**[Tiếng Hàn](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (dự kiến dịch)

---
<a id="ko"></a>
# AI (искусственный интеллект) x Бизнес #1 Страхование_01_модель_классификации

Это интерактивное пособие по созданию модели классификации, которая по 63 326 записям о страховании путешествий из центра выплат страховой компании заранее отбирает клиентов, готовых подать заявление на выплату. Можно следовать, нажимая кнопки, и запускать тот же код в Google Colab. В шести частях: обработка пропусков и выбросов → сравнение пяти моделей → порог и стоимость → дерево правил, перенесённое из лучшей модели в условия → приложение для принятия решений.

- Текст: Ahn Sangsun (генеральный директор M-Robo)
- Лицензия: CC BY-NC 4.0 (код, текст, рисунки). Данные соответствуют условиям первоисточника.
- Публичный адрес: https://adminmrobo.github.io/ai-biz-insurtech-01/ (имя репозитория выбрал автор)

## Язык

| Язык | Папка | Статус |
|---|---|---|
| 한국어 | `/` | Оригинал |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Перевод в процессе (добавим за один раз после вставки рисунков персонажей) |

Выбирается в верхнем правом углу страницы. Выбор запоминается в браузере (`it1_lang`), а также можно добавить `?lang=xx` к адресу. Для языка, которого ещё нет, выводится уведомление, и остаётся корейская версия.

## Список эпизодов

| Эпизод | Файлы | Название | Тип |
|---|---|---|---|
| 1 | `1_claim_question.html` | Заявок всего 1,5%: ловушка точности | Разбор · контрольных вопросов 4 |
| 2 | `2_data_cleaning.html` | Не удаляем, а исправляем: пропуски и выбросы | Метод · контрольных вопросов 3 |
| 3 | `3_five_models.html` | Пять моделей, пять границ | Анимация · контрольных вопросов 4 · регламент |
| 4 | `4_threshold_lab.html` | Лаборатория порогов и стоимости | Лаборатория · контрольных вопросов 3 · практических заданий 4 |
| 5 | `5_surrogate_tree.html` | Дерево, имитирующее лучшую модель | Разбор · контрольных вопросов 4 |
| 6 | `6_judge_app.html` | Справочник становится решением: приложение-судья | Итоги · контрольных вопросов 4 · регламент |

Главная страница `index.html` · эталон для преподавателя `answers.html` (#a1 … #a6)

## Папка

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## данные

- **Реальные открытые учебные данные** (Travel Insurance, 63 326 строк × 11 столбцов). Источник: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Эта серия **не создаёт синтетических данных и не увеличивает данные аугментацией (SMOTE и т.п.).** Дисбаланс (заявки 1,46%) решается через `class_weight='balanced'` и порог.
- Столбцы: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (цель предсказания)
- Обработка (эпизод 2, `clean()` в `code/common.py`): пропуск Gender → Unknown · Duration ≤ 0 → 22 (медиана), > 731 → 731 · Age > 100 → 36 (медиана) · Net Sales в верхних/нижних 0,1% → −112 ~ 399,6 · Commission в верхних 0,1% → 186,71 · Destination: 10 стран с наибольшим числом + OTHER. Строки не удаляются.
- Разбиение: стратифицированно 80:20, `random_state=42` → обучение 50 660 (заявок 742) / тест 12 666 (заявок 185). Номера строк записаны в `data/split.csv`.
- Базовая линия («никто не подаёт заявку»): точность на тесте 98,54%, полнота 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Внимание

Учебный пример; не является советом по страхованию, страховым взносам или выплатам. Реальные страховые решения и расчёт взносов следуют правилам регулятора и актуарным стандартам. Использование признаков, невыгодных отдельным группам (например, пола или возраста), может быть запрещено или ограничено.

---

<a id="vi"></a>

**[Tiếng Hàn](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (dự kiến dịch)

---
<a id="ko"></a>
# AI (Trí tuệ nhân tạo) x Kinh doanh #1 Insurtech_01_Mô hình phân loại

Đây là giáo trình tương tác xây dựng mô hình phân loại để dự đoán trước khách hàng sẽ yêu cầu bồi thường, dựa trên 63.326 hồ sơ đăng ký bảo hiểm du lịch tích lũy tại trung tâm bồi thường của công ty bảo hiểm. Chỉ cần bấm nút để làm theo, và có thể chạy nguyên mã đó trên Google Colab. Gồm sáu tập: xử lý giá trị thiếu và ngoại lai → so sánh năm mô hình → ngưỡng và chi phí → mô hình thay thế chuyển mô hình tốt nhất thành câu lệnh điều kiện → ứng dụng phán quyết.

- Viết bởi: Ahn Sangsun (Giám đốc điều hành M-Robo)
- Giấy phép: CC BY-NC 4.0 (mã, bài viết, hình). Dữ liệu tuân theo điều kiện của nguồn gốc.
- Địa chỉ công khai: https://adminmrobo.github.io/ai-biz-insurtech-01/ (tên kho lưu trữ do tác giả quyết định)

## Ngôn ngữ

| Ngôn ngữ | Thư mục | Trạng thái |
|---|---|---|
| 한국어 | `/` | Bản gốc |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Dự kiến dịch (sẽ dịch một lượt sau khi thêm hình nhân vật) |

Chọn ở hộp ngôn ngữ phía trên bên phải trang. Lựa chọn được ghi nhớ trong trình duyệt (`it1_lang`), cũng có thể thêm `?lang=xx` vào địa chỉ. Với bản ngôn ngữ chưa có, khi chọn chỉ hiện thông báo và vẫn ở bản tiếng Hàn.

## Danh sách tập

| Tập | Tệp | Tiêu đề | Loại |
|---|---|---|---|
| 1 | `1_claim_question.html` | Yêu cầu bồi thường chỉ 1,5%: cạm bẫy của độ chính xác | Dạng giải thích · 4 câu hỏi kiểm tra |
| 2 | `2_data_cleaning.html` | Đừng xóa, hãy sửa: giá trị thiếu và ngoại lai | Dạng phương pháp · 3 câu hỏi kiểm tra |
| 3 | `3_five_models.html` | Năm mô hình, năm ranh giới | Dạng hoạt hình · 4 câu hỏi kiểm tra · Hướng dẫn |
| 4 | `4_threshold_lab.html` | Phòng thí nghiệm ngưỡng và chi phí | Dạng phòng thí nghiệm · 3 câu hỏi kiểm tra · 4 bài thực hành |
| 5 | `5_surrogate_tree.html` | Cái cây bắt chước mô hình tốt nhất | Dạng giải thích · 4 câu hỏi kiểm tra |
| 6 | `6_judge_app.html` | Hướng dẫn chính là phán quyết: ứng dụng phán quyết bồi thường | Dạng tổng kết · 4 câu hỏi kiểm tra · Hướng dẫn |

Trang đầu `index.html` · Đáp án cho giảng viên `answers.html` (#a1 … #a6)

## Thư mục

```
├── index.html                처음 화면 (식구 · 공통 소재 · 연구 지도 · 보는 법)
├── 1_claim_question.html … 6_judge_app.html
├── answers.html              교육자용 정답
├── 404.html                  GitHub Pages 용
├── code/                     정식 코드: common.py, f1.py ~ f6.py
│   └── easy/                 초보용 코드: e1.py ~ e6.py (def·for·lambda·들여쓰기 없음)
├── data/                     split.csv (학습/시험 나누기), surrogate_tree.json (6편 판정 규칙)
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_6.md
├── README.md · LICENSE.md · .nojekyll
```

## Dữ liệu

- **Dữ liệu thực công khai dùng cho học tập** (Travel Insurance, 63.326 dòng × 11 cột). Nguồn gốc: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Loạt bài này **không tạo dữ liệu giả và không tăng cường dữ liệu (SMOTE v.v.).** Sự mất cân bằng (bồi thường 1,46%) được xử lý bằng `class_weight='balanced'` và ngưỡng.
- Cột: Agency · Agency Type · Distribution Channel · Product Name · Duration · Destination · Net Sales · Commision (in value) · Gender · Age · Claim (đối tượng dự đoán)
- Xử lý (tập 2, `clean()` trong `code/common.py`): Gender thiếu → Unknown · Duration ≤ 0 → 22 (trung vị), > 731 → 731 · Age > 100 → 36 (trung vị) · Net Sales top/bottom 0,1% → −112 ~ 399,6 · Commission top 0,1% → 186,71 · Destination top 10 nước + OTHER. Không xóa dòng nào.
- Chia dữ liệu: phân tầng 80:20, `random_state=42` → huấn luyện 50,660 (742 có yêu cầu bồi thường) / kiểm tra 12,666 (185 có yêu cầu bồi thường). Được ghi theo số dòng trong `data/split.csv`.
- Đường cơ sở ("tất cả không có yêu cầu bồi thường"): độ chính xác kiểm tra 98,54%, độ phủ 0%.
- 재현: `TI_DATA=<원본 csv 경로> python code/f1.py` … `f6.py` (경로를 주지 않으면 원본 주소에서 읽습니다).

## Lưu ý

Đây là ví dụ phục vụ giáo dục, không phải tư vấn về việc mua bảo hiểm, phí bảo hiểm hay bồi thường. Thẩm định và định phí bảo hiểm thực tế tuân theo quy định giám sát và tiêu chuẩn tính toán bảo hiểm. Việc sử dụng các đặc điểm gây bất lợi cho một nhóm nào đó (ví dụ giới tính, tuổi) có thể bị cấm hoặc hạn chế.
