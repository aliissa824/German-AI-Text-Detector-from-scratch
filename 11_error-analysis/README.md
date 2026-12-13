[← 10 · Humanizer attack](../10_humanizer-attack/)

# 11 · Error analysis: what did the models really learn?

Step 10's behavioral tests found a shortcut: no human text has a line break, but most AI texts do. Here we measure how much the models rely on it, and check other surface features (formatting, punctuation, spelling) for more shortcuts.

**Result: line breaks are the only real shortcut, and only the two mmBERT models learned it. Give a human text paragraphs and mmBERT-base calls it AI 79% of the time (instead of 7%). Without line breaks, the mmBERT models lose about 1.7 points but are still the best.**

## Output format

`results/` holds `surface-features.csv`, `line-break-test.csv`, `caught-by-generator.csv`, `predictions.csv` (every model's prediction per text and version, no texts) and the two charts. Ten real rows from `predictions.csv` (0 = human, 1 = AI-generated, 2 = AI-assisted):

| id | label | version | TF-IDF | DistilBERT | XLM-R | mmBERT-small | mmBERT-base |
|---|---|---|---|---|---|---|---|
| human-48 | 0 | original | 0 | 0 | 0 | 0 | 0 |
| human-48 | 0 | human + paragraphs | 0 | 0 | 0 | **2** | **2** |
| human-105 | 0 | original | 0 | 0 | 0 | 0 | 0 |
| human-105 | 0 | human + paragraphs | 0 | 0 | 0 | **2** | **2** |
| assisted-977 | 2 | original | 2 | 2 | 2 | 2 | 2 |
| assisted-977 | 2 | no line breaks | 2 | 2 | 2 | 2 | **0** |
| assisted-1778 | 2 | original | 2 | 2 | 2 | 2 | 2 |
| assisted-1778 | 2 | no line breaks | 2 | 2 | 2 | **0** | **0** |
| generated-47 | 1 | original | 1 | 1 | 1 | 1 | 1 |
| generated-47 | 1 | no line breaks | 1 | 1 | 1 | 1 | 1 |

## Surface features

Share of training texts with each feature:

<img src="results/surface-features.png" alt="Share of human, AI-generated and AI-assisted training texts with each surface feature" width="720">

- **Line breaks:** 0% of human texts, but 73% of AI-generated and 53% of AI-assisted ones, always as empty lines between paragraphs. The human texts come from PDFs, and the cleanup in step 01 joined their lines.
- **Everything else** differs less, and mostly between AI-generated texts and the other two. AI-assisted texts keep the human's citations, quotes and dashes, so these features don't separate human from AI-assisted.
- **DeepSeek** puts line breaks in only 27% of its AI-assisted texts (the others 56–66%), one more reason its texts are the hardest to catch (step 09).

## Line-break test

Every model on three versions of the test set: as it is, with all line breaks removed, and with the human texts split into paragraphs (an empty line after every 4 sentences, like the AI texts).

| Model | Accuracy: original → no line breaks | AI-assisted caught: original → no line breaks | Human texts flagged: original → with paragraphs |
|---|---|---|---|
| TF-IDF | 91.6% → 91.6% | 88.9% → 88.9% | 8.5% → 8.5% |
| DistilBERT German | 91.3% → 91.3% | 97.3% → 97.3% | 20.1% → 20.1% |
| XLM-RoBERTa base | 92.8% → 92.8% | 98.0% → 98.0% | 17.8% → 17.8% |
| mmBERT-small | 96.3% → 94.6% | 95.2% → 90.8% | 4.6% → **85.1%** |
| mmBERT-base * | 95.6% → 93.9% | 96.4% → 93.7% | 7.3% → **79.0%** |

\* Hassan's public model ([HassanHijazi/german-ai-text-mmbert-base](https://huggingface.co/HassanHijazi/german-ai-text-mmbert-base)). In our run it scores 95.6%, about one point below Hassan's own evaluation (96.6%), probably because we predict in half precision (fp16).

<img src="results/line-break-test.png" alt="AI-assisted texts caught and human texts flagged, per model, with and without line breaks" width="720">

- **Only mmBERT reacts.** TF-IDF, DistilBERT and XLM-R give exactly the same results, because their tokenizers treat a line break like a space. mmBERT's tokenizer keeps it as a token, so the two best models are the ones that learned the shortcut.
- **Paragraphs make human texts look like AI.** Any human text pasted with paragraphs (from Word or a web page) would likely be flagged. The real share is even higher than 79–85%: 17% of the human texts are too short to get a paragraph and stayed unchanged.
- **The fix is simple:** remove line breaks before predicting. That costs mmBERT about 1.7 points, and it stays ahead of every other model.

## Errors that are left

mmBERT-base on the test set without line breaks:

| True ↓ / predicted → | human | AI-generated | AI-assisted |
|---|---|---|---|
| human | 847 | 0 | 67 |
| AI-generated | 3 | 872 | 37 |
| AI-assisted | 57 | 2 | 852 |

Almost all errors are human ↔ AI-assisted. AI-generated texts are caught 99.7% of the time. DeepSeek's AI-assisted texts stay the weak spot (85% caught, other generators 95–97%).

## How to run

Open `error_analysis.ipynb` on a GPU with `HF_TOKEN` set (the dataset is private) and run all cells.

---

[← 10 · Humanizer attack](../10_humanizer-attack/) -- [12 · Deployment →](../12_deployment/)
