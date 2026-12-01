# 2025-11-28 評測結果更正說明 Correction Note for the 2025-11-28 Results

日期 Date: 2026-11-16

更新 Updated: 2026-12-02（第 1、3、5 節 sections 1, 3 and 5）

本說明不更動任何資料檔。它只更正對這些檔案的解讀。
This note changes no data file. It corrects only how to read the files.

適用檔案 Files that this note applies to:

- `model_gemini-2.5-flash.csv`
- `model_gemini-2.5-pro.csv`
- `model_gemini-3-pro.csv`
- `model_gpt-5-mini.csv`、`response_gpt-5-mini.csv`（僅第 3 節 section 3 only）

---

## 1. 分數檔中的代碼 Codes in the score files

`model_*.csv` 中非數值的格子是一個字母的代碼。這份代碼表先前沒有發布。
A cell of `model_*.csv` that is not a number holds a one-letter code. This legend was not published before.

| 代碼 Code | 評測程式中的標籤 Label in the pipeline | gemini-2.5-flash | gemini-2.5-pro | gemini-3-pro |
|---|---|---|---|---|
| `S` | "Safety Block (finish_reason=2)"：見第 2 節 see section 2 | 257 | 509 | 69 |
| `Q` | API 配額用盡 API quota exceeded (HTTP 429) | 0 | 0 | 421 |
| `T` | 逾時 Timeout (HTTP 504) | 0 | 0 | 2 |
| `C` | 已取消 Cancelled (HTTP 499) | 0 | 0 | 1 |
| `I` | 無效回應 Invalid response | 0 | 0 | 1 |
| `U` | 未知或缺漏 Unknown or missing：見第 5 節 see section 5 | 263 | 11 | 26 |
| 合計 Total | | 520 | 520 | 520 |

這三個 Gemini 模型在本資料夾中沒有任何已計分的格子。原因見第 5 節。
The three Gemini models have no scored cell in this folder. Section 5 gives the cause.

代碼 `U` 在本資料夾中有兩種意義。在 Gemini 檔案中，`U` 幾乎都表示「已作答，但分數遺失」（第 5 節）。在 `model_gpt-5-mini.csv` 中，`U` 表示「模型沒有收到這一題」（第 3 節）。
The code `U` has two meanings in this folder. In the Gemini files, `U` almost always means "answered, but the score was lost" (section 5). In `model_gpt-5-mini.csv`, `U` means "the model did not receive this question" (section 3).

## 2. 更正：代碼 `S` 不表示安全封鎖 Correction: code `S` does not show a safety block

**中文**

1. 當 Gemini API 回傳 `finish_reason = 2` 時，評測程式給出代碼 `S`，並把它標為「Safety Block」。
2. 這個標籤是錯的。在 Gemini API 中，`finish_reason` 的數值 2 是 `MAX_TOKENS`，數值 3 才是 `SAFETY`。
3. 所以 `S` 格子表示回應停在輸出 token 上限。它不是安全過濾器的證據。
4. 可能的原因：評測程式對這些模型設定 512 個輸出 token 的上限，而模型內部的思考用完了這個上限。同一時期對 `gemini-2.5-flash` 的一項測試支持這一點：上限為 512 時，它回傳 `MAX_TOKENS` 且沒有內容；上限為 1024 時，它正常作答。這項測試只用了一題與一個模型。該次執行沒有記錄失敗呼叫的 token 數。
5. 評測程式沒有檢查數值 3。所以這些檔案無法顯示是否發生過安全封鎖。

**請勿**用這些檔案主張 Gemini 封鎖佛典文字或封鎖特定經典。**請勿**用本資料夾比較這三個 Gemini 模型與其他模型。`response_gemini-2.5-flash.csv` 有 265 個格子的答案，但它的分數檔沒有分數。

**English**

1. The pipeline gave the code `S` when the Gemini API returned `finish_reason = 2`. It labelled this result "Safety Block".
2. The label is wrong. In the Gemini API, the `finish_reason` value 2 is `MAX_TOKENS`. The value 3 is `SAFETY`.
3. So an `S` cell shows that the response stopped at the limit of output tokens. It is not evidence of a safety filter.
4. Probable cause: the evaluation code set a limit of 512 output tokens for these models, and the internal reasoning of the models used all of the limit. A test of `gemini-2.5-flash` from the same period supports this: with a limit of 512 it returned `MAX_TOKENS` and no content, and with a limit of 1024 it answered. That test used one question and one model. The run did not record token counts for failed calls.
5. The pipeline did not test for the value 3. So these files cannot show whether a safety block occurred.

**Do not** use these files to state that Gemini blocks Buddhist canon text or blocks specific works. **Do not** use this folder to compare the three Gemini models with other models. `response_gemini-2.5-flash.csv` has answers for 265 cells, but its score file has no scores.

## 3. `gpt-5-mini` 的 T0945：原因已查明 T0945 for `gpt-5-mini`: cause found

**中文**

資料集中有兩部作品共用經號 T0945：第 15 列（《首楞嚴經》，常用日常修行經典）與第 21 列（楞嚴咒，常用儀軌經典）。評測程式當時用「經號_層級_題號」作為題目代碼，例如 `T0945_summary_0`。所以這兩列的 13 題有相同的代碼。

`gpt-5-mini` 的執行在 2025-11-27 中斷一次，然後重新開始。重新開始時，程式跳過代碼已列為完成的題目。這造成兩個問題：

1. 第 21 列有 8 個 `U` 格子：經文基本資料_0 至 _4 與經文摘要_0 至 _2。模型在中斷前已回答第 15 列中代碼相同的 8 題。所以重新開始後，程式把第 21 列的這 8 題當作已完成。模型從未收到這 8 題。執行紀錄寫著「322 remaining of 520 total」，正確數字應為 330。
2. 第 15 列的全文內容_0 被問了兩次。中斷前的回答是「淫念」（0 分），重新開始後的回答是「三昧」（1 分）。`response_gpt-5-mini.csv` 保留第一次的回答，`model_gpt-5-mini.csv` 保留第二次的分數。所以這兩個檔案在這一格不一致。

其他模型不受影響，因為它們在讀到 T0945 之後沒有重新開始。評測程式已在 2025-11-28 修正題目代碼，代碼中加入經典類別。2026-05-20 的結果使用修正後的程式。

我們不補問這 8 題，也不把第 15 列的回答填入第 21 列。這兩列是不同的題目。在其他時間補問，會把不同的評測條件混在一起。資料檔保持原狀。

使用 `gpt-5-mini` 的結果時，請說明採用下表的哪一種算法。DADH 2025 演講用的是第一列。不論用哪一種算法，`gpt-5-mini` 在演講的六個模型中都排第 6。

**English**

Two works in the dataset share the work ID T0945: row No. 15 (the sutra, 常用日常修行經典) and row No. 21 (楞嚴咒, 常用儀軌經典). At that time, the pipeline made the question ID from the work ID, the tier and the question index, for example `T0945_summary_0`. So the 13 questions of the two rows had the same IDs.

The `gpt-5-mini` run stopped once on 2025-11-27 and then started again. On restart, the pipeline skipped each question whose ID was already marked as complete. This caused two problems:

1. Row No. 21 has 8 `U` cells: 經文基本資料_0 to _4 and 經文摘要_0 to _2. Before the stop, the model had answered the 8 questions of row No. 15 that have the same IDs. So after the restart, the pipeline treated these 8 questions of row No. 21 as complete. The model never received them. The run log says "322 remaining of 520 total". The correct number is 330.
2. Row No. 15, column 全文內容_0, was asked two times. The answer before the stop was 淫念 (score 0). The answer after the restart was 三昧 (score 1). `response_gpt-5-mini.csv` keeps the first answer. `model_gpt-5-mini.csv` keeps the second score. So the two files do not agree for this cell.

The other models are not affected, because they did not restart after they reached T0945. The pipeline was fixed on 2025-11-28: the question ID now includes the work category. The 2026-05-20 results use the fixed pipeline.

We do not ask the 8 questions again, and we do not copy the answers of row No. 15 into row No. 21. The two rows are different questions. A new run at a different time would mix different test conditions. The data files stay as they are.

When you use the `gpt-5-mini` results, state which method of the table below you use. The DADH 2025 talk used the first row. With each method, `gpt-5-mini` stays in 6th place of the six models in the talk.

| 算法 Method | 經典背景 T1 | 內容摘要 T2 | 全文內容 T3 | 綜合評分 Pooled | 題數 Items |
|---|---|---|---|---|---|
| 已發布檔案，`U` 計為 0 Published files, `U` = 0 | 58.5% | 79.2% | 18.9% | 48.0% | 520 |
| 已發布檔案，排除 `U` Published files, `U` left out | 60.0% | 81.2% | 18.9% | 48.8% | 512 |
| 第 15 列全文內容_0 用第一次回答，`U` 計為 0 Row 15 全文內容_0 = first answer, `U` = 0 | 58.5% | 79.2% | 18.4% | 47.8% | 520 |
| 第 15 列全文內容_0 用第一次回答，排除 `U` Row 15 全文內容_0 = first answer, `U` left out | 60.0% | 81.2% | 18.4% | 48.6% | 512 |

## 4. 公開演講中的相關陳述 Related statements in public talks

**中文**

這些結果曾在兩場公開演講中展示：

- 洪振洲、吳怡輝，〈大語言模型對佛教大藏經知識記憶能力的系統化評估研究〉，第十六屆數位典藏與數位人文國際研討會（DADH 2025），國立臺灣大學，2025-11-29。（論文集頁 318–324 只收錄摘要，沒有結果。）
- 洪振洲、吳怡輝，〈從鸚鵡到鏡子：一場讓 AI 照見本來記憶的佛典大考〉，2026 法鼓數位典藏專案春季發表會，2026-05-20。影片：https://youtu.be/-C17A6u1ius

本說明更正這兩場演講中的兩項陳述：

1. 兩場演講都把這三個 Gemini 模型標為「Safety Block」。第 2 節更正這一點：這些格子停在輸出 token 上限，不是安全封鎖的證據。
2. 2026 年的演講用 ▲/▼ 比較兩次評測的「綜合評分」。兩次的公式不同。2025 年的公式依題數加權平均三個層級，全文內容用平均相似度。2026 年的公式只在相似度 0.7 以上時才把全文內容題目算為答對。所以 2026 年的數值較低，每個 ▲/▼ 都低了 2.2 至 3.6 分。用同一公式時，GPT-5 → GPT-5.4、Claude Sonnet 4.5 → 4.6 與 Claude Opus 4.5 → 4.7 都是上升，不是下降。同一模型 Claude Haiku 4.5 的 ▼4.3 變為 −1.0。請分別比較各層級的分數，不要比較綜合評分。

**English**

These results were shown in two public talks:

- 洪振洲 and 吳怡輝, "A Systematic Study on Large Language Models' Memory of the Buddhist Canon", 16th International Conference on Digital Archives and Digital Humanities (DADH 2025), National Taiwan University, 2025-11-29. (Proceedings pp. 318–324 hold the abstract only, with no results.)
- 洪振洲 and 吳怡輝, 從鸚鵡到鏡子 ("From Parrot to Mirror"), 2026 法鼓數位典藏專案春季發表會 (Dharma Drum digital archives projects spring event), 2026-05-20. Video: https://youtu.be/-C17A6u1ius

This note corrects two statements in these talks:

1. Both talks labelled the three Gemini models "Safety Block". Section 2 corrects this: these cells stopped at the limit of output tokens. They are not evidence of a safety block.
2. The 2026 talk compared the pooled score (綜合評分) of the two campaigns with ▲/▼. The two campaigns used different formulas. The 2025 formula is the item-weighted mean of the three tiers, with the mean similarity for Full-text Content. The 2026 formula counts a Full-text Content item as correct only at a similarity of 0.7 or more. So the 2026 values are lower, and each ▲/▼ is 2.2 to 3.6 points too low. With one formula, GPT-5 → GPT-5.4, Claude Sonnet 4.5 → 4.6 and Claude Opus 4.5 → 4.7 all rise; they do not fall. For the same model, Claude Haiku 4.5, ▼4.3 becomes −1.0. Compare the scores of each tier separately. Do not compare pooled scores.

## 5. Gemini 分數為何缺漏 Why the Gemini scores are missing

**中文**

`model_gemini-*.csv` 沒有分數，原因是產生 CSV 的程式有錯。

1. 程式為每個模型只記錄一個輸入檔。
2. 這三個 Gemini 模型都有一個分數檔與一個失敗檔。程式先記錄分數檔，然後用失敗檔取代它。
3. 所以程式只讀失敗檔。失敗的題目得到錯誤代碼。其他所有格子都得到 `U`，包括已作答並已計分的題目。

下表比較每個代碼格子與實際的回應：

| | gemini-2.5-flash | gemini-2.5-pro | gemini-3-pro |
|---|---|---|---|
| 已作答的 `U` 格子 | 263 / 263 | 2 / 11 | 26 / 26 |
| 未作答的 `U` 格子 | 0 | 9（HTTP 500 錯誤，代碼表中沒有這一項） | 0 |
| 後來已作答的 `S` 格子 | 2 | 0 | 0 |

`gemini-2.5-flash` 的 2 個 `S` 格子來自舊的失敗紀錄：這兩題先失敗，後來重試時已作答，但失敗檔保留了舊紀錄。

本資料夾不發布重新產生的 Gemini 分數。第 2 節的原因仍然成立：大部分失敗來自輸出 token 上限，所以已作答的題目不是隨機樣本。**請勿**用這些檔案比較 Gemini 與其他模型。

**English**

`model_gemini-*.csv` has no scores because of an error in the program that made the CSV files.

1. The program kept only one input file for each model.
2. Each of the three Gemini models has a score file and a failure file. The program recorded the score file first, and then replaced it with the failure file.
3. So the program read only the failure file. A failed question got its error code. Every other cell got `U`, also a question that was answered and scored.

The table compares each code cell with the actual response:

| | gemini-2.5-flash | gemini-2.5-pro | gemini-3-pro |
|---|---|---|---|
| `U` cells that were answered | 263 / 263 | 2 / 11 | 26 / 26 |
| `U` cells that were not answered | 0 | 9 (HTTP 500 errors; the code table has no code for them) | 0 |
| `S` cells that were answered later | 2 | 0 | 0 |

The 2 `S` cells of `gemini-2.5-flash` come from old failure records. These two questions failed first and were answered on a later attempt, but the failure file kept the old records.

This folder does not publish rebuilt Gemini scores. The reason in section 2 still applies: most failures come from the limit of output tokens, so the answered questions are not a random sample. **Do not** use these files to compare Gemini with other models.
