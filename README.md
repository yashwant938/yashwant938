<picture>
  <source media="(max-width: 600px)" srcset="./assets/header-mobile.svg" />
  <img src="./assets/header.svg" width="100%" alt="Yashwant Singh Rana · Software engineer working on compilers and applied AI" />
</picture>

<p align="center">
  <strong><a href="https://yashwant-rana.vercel.app/">Portfolio ↗</a></strong> &nbsp; · &nbsp;
  <a href="#user-content-selected-work">Projects</a> &nbsp; · &nbsp;
  <a href="#user-content-open-source">Open&nbsp;source</a> &nbsp; · &nbsp;
  <a href="#user-content-interactive-labs">Labs</a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/yash-rana-3a7252265/">LinkedIn ↗</a>
</p>

At **IBM India Software Labs**, I fixed 8+ production defects in the IBM Z C/C++ compiler and built a tool for looking up compiler diagnostics. I studied computer science at **IIIT Delhi (M.Tech)**.

You can [trace a linker fix from bug to patch](https://github.com/qualcomm/eld/pull/2207) or [change a headphone ranking with one rating](https://yashwant-rana.vercel.app/labs/signal/).

## Selected work

### [Review Lab · GPT-2 and T5 summarization](https://github.com/yashwant938/CSE508_Winter2024_A4_MT23107)

A customer praised a syrup **pump**. Both models wrote “Great syrup.” They changed the product, yet scored **0.50** on ROUGE-L F1. Copying the first 16 words kept the product right and scored just **0.25**.

I fine-tuned both models on **6,000 Amazon reviews** and built an explorer for **1,536 predictions**. Open it on the pump example, inspect the evidence, then write a title of your own and watch the scores change.

**[Download the offline demo ↓](https://github.com/yashwant938/CSE508_Winter2024_A4_MT23107/raw/refs/heads/main/demo/review-lab.zip)** · [Three-minute walkthrough](https://github.com/yashwant938/CSE508_Winter2024_A4_MT23107/blob/main/WALKTHROUGH.md) · [Run new reviews](https://github.com/yashwant938/CSE508_Winter2024_A4_MT23107/blob/main/WALKTHROUGH.md#run-a-new-review-through-both-models)

<details>
<summary><strong>Inside the experiment</strong> · 512 test reviews and 28 Python tests</summary>

Extract the ZIP and open `review-lab.html` to explore saved predictions. The Python CLI runs new reviews with local checkpoints.

[![Test ROUGE-L F1 on 512 reviews. GPT-2 scored 0.1275, T5-small 0.1255, and lead-16 0.0974.](./assets/projects/review-benchmark.svg)](https://github.com/yashwant938/CSE508_Winter2024_A4_MT23107/blob/main/results/t5-comparison/REPORT.md)

GPT-2 scored higher on 87 reviews, T5-small on 88, and they tied on 337. The paired analysis found no clear winner.

#### Engineering challenges and how I handled them

| Challenge | What I built or tested |
| --- | --- |
| Repeated reviews could inflate scores | I excluded **7,453 previously used rows** and screened full reviews and model inputs for duplicates. The filter caught **10 exact duplicates** while building the new test set. |
| Different tokenizers could give one model more context | I fed both models the same review text, checked T5 for silent truncation, and computed training loss only on the target summary tokens. |
| A higher ROUGE score could hide factual errors | Before generating test predictions, I defined a rubric covering **48 facts across 24 reviews**. The audit also checked **111 generated claims** against the source text. |

**What the audit showed**

GPT-2 preserved **0 of 48** selected facts, T5-small preserved **4**, and the longer baseline preserved **20**. This was a small, single-agent audit without independent review, and the outputs differed in length.

**What I’d try next**

Train on titles that name the product and a specific attribute, then compare how many details survive at similar output lengths on a new test set.

**Implementation notes**

- **New inputs.** The Python CLI verifies local checkpoint hashes, generates three candidate titles, and reports whether the input was truncated. An optional reference enables scoring after generation. The browser demo uses saved predictions.
- **Training on a laptop GPU.** Both models saw the same training examples over two epochs and 750 optimizer steps. T5-small trained in about **6.4 minutes** on an RTX 4050 Laptop GPU using BF16 mixed precision.
- **Choosing how to generate titles.** I used **512 validation reviews** to select the T5 checkpoint and decoding strategy. Greedy decoding scored **0.1347** ROUGE-L F1 versus **0.1311** for four-beam search, so I kept greedy decoding for the final test.
- **Checking the apparent lead.** I used **2,000 paired bootstrap resamples**. The 95% interval for the T5-minus-GPT-2 difference ran from **−0.0196 to +0.0156**. It included zero, and each model had only one training run.
- **Making the run repeatable.** I saved the split manifest and reloadable checkpoints, verified T5 checkpoint hashes, and added safeguards so interrupted evaluation can resume only with matching inputs and configuration. The project has **28 passing offline Python tests**. Browser checks compare both metrics against all 1,536 saved predictions.

[Inspect the audit annotations](https://github.com/yashwant938/CSE508_Winter2024_A4_MT23107/blob/main/results/t5-comparison/audit_annotations.json) · [View the split manifest](https://github.com/yashwant938/CSE508_Winter2024_A4_MT23107/blob/main/results/t5-comparison/protocol/manifest.json)

[Full benchmark](https://github.com/yashwant938/CSE508_Winter2024_A4_MT23107/blob/main/results/t5-comparison/REPORT.md) · [Reproduce the experiment](https://github.com/yashwant938/CSE508_Winter2024_A4_MT23107/blob/main/COMPARISON.md)

</details>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://yashwant-rana.vercel.app/labs/signal/"><img src="./assets/projects/signal-cover.svg" width="100%" alt="Open Signal Recommendation Lab" /></a>
<h3><a href="https://yashwant-rana.vercel.app/labs/signal/">Signal · Headphone Lab</a></h3>
Rate a pair of headphones. See which listeners or products shaped the next pick and compare it with a popularity baseline.
<p><code>React</code> <code>TypeScript</code> <code>Recharts</code></p>
<a href="https://yashwant-rana.vercel.app/labs/signal/"><strong>Try Signal ↗</strong></a> · <a href="https://github.com/yashwant938/portfolio-/tree/main/projects/signal">Methods</a>
</td>
<td width="50%" valign="top">
<a href="https://yashwant-rana.vercel.app/#real-estate"><img src="./assets/projects/estate-cover.svg" width="100%" alt="Explore Real Estate Aggregator" /></a>
<h3><a href="https://github.com/yashwant938/E-Commerce">Real Estate Aggregator</a></h3>
Search property listings and follow the path to a PDF contract. This prototype connects accounts, payments, and listing records.
<p><code>PHP</code> <code>Slim</code> <code>MySQL</code> <code>Razorpay</code></p>
<a href="https://github.com/yashwant938/E-Commerce"><strong>Read the code ↗</strong></a> · <a href="https://yashwant-rana.vercel.app/#real-estate">Case study</a>
</td>
</tr>
</table>

### [Legal Lens · Search across 1,871 pages](https://github.com/ZainiiiBoyx278/legal-lens)

I helped build page-linked retrieval for a historical legal corpus. Splitting passages to fit the encoder cut oversized inputs from **22% to zero**. On 80 positive queries, BM25 still found a relevant passage in the top five more often than hybrid search (**86.25% vs. 80%**).

[Read the evaluation](https://github.com/ZainiiiBoyx278/legal-lens/blob/main/backend/evaluation/retrieval_v2/README.md) · [My merged changes](https://github.com/ZainiiiBoyx278/legal-lens/pulls?q=is%3Apr+author%3Ayashwant938+is%3Amerged)

## Open source

**[Qualcomm ELD](https://github.com/qualcomm/eld/pulls?q=is%3Apr+author%3Ayashwant938)** · C++ and LLVM

When a linker script redeclared a symbol, the warning left developers searching for the offending line. I added source locations to the diagnostic and checked both regression cases across six target configurations. [See the patch and tests in #2207](https://github.com/qualcomm/eld/pull/2207).

Four more merged fixes cover a [layout crash](https://github.com/qualcomm/eld/pull/2065), [numeric optimization flags](https://github.com/qualcomm/eld/pull/2011), [ARM and AArch64 LTO output](https://github.com/qualcomm/eld/pull/2129), and [missing map entries](https://github.com/qualcomm/eld/pull/2336).

**[Haystack integrations](https://github.com/deepset-ai/haystack-core-integrations)** · Python and LLM tooling

I fixed two cases where valid values disappeared in transit. The Hugging Face integration now [preserves empty tool arguments](https://github.com/deepset-ai/haystack-core-integrations/pull/4297), and the NVIDIA ranker [keeps metadata values such as zero and false](https://github.com/deepset-ai/haystack-core-integrations/pull/4233).

[Browse upstream pull requests ↗](https://github.com/pulls?q=is%3Apr+author%3Ayashwant938+-user%3Ayashwant938)

## Interactive labs

| Explore | Try this |
| --- | --- |
| [System Design Mastery Atlas](https://github.com/yashwant938/System-Design-Compelte-Guide) | Watch the walkthrough or [open the guide](https://system-design-guide.yashwant938.workers.dev) to explore hashing and Raft elections. |
| [C++ Concepts and Systems Lab](https://yashwant-rana.vercel.app/#cpp-systems) | Step through [object layout](https://yashwant-rana.vercel.app/labs/cpp-oop/), [threads](https://yashwant-rana.vercel.app/labs/cpp-threading/), or [STL containers](https://yashwant-rana.vercel.app/labs/cpp-stl/). |
| [Clang assembly sandbox](https://github.com/yashwant938/yashwant938/issues/new?template=sandbox-clang.yml) | Submit a C++ snippet in a public GitHub issue and compare assembly across optimization levels. |

<details>
<summary><strong>More projects, research, and coding practice</strong></summary>

- [LLVM BugSquad](https://github.com/yashwant938/LLVMBugSquad) · [Case study](https://yashwant-rana.vercel.app/archive.html#llvm-bugsquad) · [Source &amp; setup](https://github.com/yashwant938/LLVMBugSquad#readme)
- [NewsScript](https://github.com/yashwant938/NewsScript) · [Case study](https://yashwant-rana.vercel.app/archive.html#newsscript) · [Source &amp; setup](https://github.com/yashwant938/NewsScript#readme)
- [MoodPet](https://yashwant-rana.vercel.app/archive.html#moodpet) · [Source &amp; setup](https://github.com/yashwant938/MoodPet)
- [Quizzes by Iron](https://yashwant-rana.vercel.app/archive.html#quizzes-by-iron) · [Open app](https://quizzesbyiron.vercel.app) · [Source](https://github.com/yashwant938/quizzesbyiron)
- [Bioinformatics Literature &amp; Graph Explorer](https://yashwant-rana.vercel.app/archive.html#bio-literature) · [Graph explorer](https://github.com/yashwant938/3DKnolwedgeGraph) · [Mining pipeline](https://github.com/yashwant938/ExtremophilesData)
- [Android Image Classifier](https://yashwant-rana.vercel.app/archive.html#android-classifier) · [Android source](https://github.com/yashwant938/ImageClassification)
- [Voice–Vision: Image Captioning](https://yashwant-rana.vercel.app/archive.html#image-captioning)
- [Decrypter &amp; Analyzer](https://yashwant-rana.vercel.app/archive.html#decrypter-analyzer) · [Source &amp; scope](https://github.com/yashwant938/Decrypter-Analyzer)

[Portfolio archive](https://yashwant-rana.vercel.app/archive.html#work) · [C++ filesystem lab](https://github.com/yashwant938/OOPD-Project) · [STL source](https://github.com/yashwant938/CompilerCppTopics)

[DSA](https://github.com/yashwant938/DSA) · [LeetCode daily work](https://github.com/yashwant938/LeetcodeDailyCode) · [A-to-Z series](https://github.com/yashwant938/AtoZ100DaysSeries) · [Earlier LeetCode practice](https://github.com/yashwant938/DailyLeetcode) · [Striver A-to-Z](https://github.com/yashwant938/StriverAtozz)

</details>

## Contribution activity

<p align="center">
  <a href="https://github.com/yashwant938?tab=overview">
    <picture>
      <source media="(max-width: 600px)" srcset="./assets/contribution-streaks-mobile.svg" />
      <img src="./assets/contribution-streaks.svg" alt="Current public GitHub contribution streak and longest streak in the year shown on the calendar below, with exact dates and automatic refreshes." width="100%" />
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://github.com/yashwant938?tab=overview">
    <img src="./assets/contributions-red.svg" alt="A neon snake eats red contribution tiles, grows, and restarts as the grid refills. Public contribution counts and streaks refresh every four hours." width="100%" />
  </a>
</p>

---

**Yashwant Singh Rana** &nbsp; · &nbsp; [Portfolio ↗](https://yashwant-rana.vercel.app/) &nbsp; · &nbsp; [Connect on LinkedIn ↗](https://www.linkedin.com/in/yash-rana-3a7252265/) &nbsp; · &nbsp; [Back to projects ↑](#user-content-selected-work)
