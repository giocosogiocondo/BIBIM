## Setup

Use Python 3.12 or newer

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
```

## Convert an IFC file

```powershell
.venv\Scripts\python benchmark_tools.py convert data/model.ifc outputs/demo/model.sqlite
```

Or run `run_gui.bat` to choose files in the GUI. IFC2X3, IFC4 and IFC4X3 ADD2 are supported.

## Ask questions

Copy the two JSON examples in `configs/` to `backend.local.json` and `pipeline.local.json`. Set your GGUF, CUDA-enabled `llama-server`, questions CSV and database paths. `examples/questions.example.csv` shows the CSV format.

```powershell
.venv\Scripts\python text_to_sql.py prepare
.venv\Scripts\python text_to_sql.py check
.venv\Scripts\python text_to_sql.py run
```

## IFC-Bench v2 evaluation

We evaluated BIBIM on the [IFC-Bench v2 dataset on Hugging Face](https://huggingface.co/datasets/sylvainHellin/ifc-bench). The [questions folder](https://huggingface.co/datasets/sylvainHellin/ifc-bench/tree/main/questions) contains `ifc-bench-v2.csv` and `eval-split-hellin2026.csv`. Join the files on `id` and select `split == "test"` to obtain the 514 questions across 31 IFC models and 19 projects. The main results use the [v2.0.5 reference answers](https://huggingface.co/datasets/sylvainHellin/ifc-bench/blob/main/docs/CHANGELOG.md).

### Question-level results

| File | Scope | Contents |
|---|---|---|
| [main_514.csv](results/main_514.csv) | All 514 test questions | Question, reference answer, selected View groups, generated SQL, execution status, SQL input tokens, final answer, judgment, four criterion ratings, judge rationale, latency and evidence scope |
| [oracle_377.csv](results/oracle_377.csv) | 377 questions answerable through the semantic Views | Top-3 coverage, View groups and paired final-answer verdicts for Top-3 and revised Oracle selection (Table 11) |

**Main evaluation.** Final-answer accuracy was **231/514 (44.94%)**. All four criteria had to be rated Yes. The denominator includes 229 incorrect answers, 47 abstentions and 7 generation errors. SQL executed on 486 questions, including one truncated result. Execution success alone does not establish answer correctness.

**View selection.** The Router covered 326/377 questions (86.47%). Top-3 yielded 182/377 correct answers (48.28%). The revised Oracle condition yielded 217/377 (57.56%). For 22 questions where Top-3 succeeded and the initial Oracle configuration failed, the repeat evaluation used the Top-3 View groups. This post hoc comparison uses prior outcomes to revise the View sets. The paired CSV supports recounting the reported results. It contains no separate SQL or judge logs for the repeat runs.

### Recalculate the counts

Run this Python snippet from the repository root. It requires only the standard library.

```python
import csv
from pathlib import Path

def load(filename):
    with (Path("results") / filename).open(encoding="utf-8-sig", newline="") as f:
        rows = list(csv.DictReader(f))
    by_id = {row["id"]: row for row in rows}
    assert len(rows) == len(by_id)
    return by_id

main = load("main_514.csv")
paired = load("oracle_377.csv")
assert len(main) == 514 and len(paired) == 377
assert set(paired) == {i for i, row in main.items() if row["evidence_scope"] == "view"}
assert all(main[i]["verdict"] == row["top3_verdict"] for i, row in paired.items())

correct = sum(row["verdict"] == "correct" for row in main.values())
executed = sum(row["sql_status"] in {"ok", "result_truncated"} for row in main.values())
print(f"Accuracy {correct}/{len(main)} ({correct / len(main):.2%}), SQL executed {executed}")
for field in ("top3_covered", "top3_correct", "oracle_correct"):
    count = sum(int(row[field]) for row in paired.values())
    print(f"{field} {count}/{len(paired)} ({count / len(paired):.2%})")
```

### Experimental settings

| Component | Study configuration |
|---|---|
| Pipeline | BIBIM 3.4.7.1, single pass, Top-3 View groups, names-only routing, column statistics, no SQL rewrites |
| Model | Gemma 4 31B IT, Q5_K_M GGUF, shared by the Router, SQL Generator and Answer Generator |
| Runtime | Windows 11, Python 3.12.14, SQLite 3.53.1, IfcOpenShell 0.8.5, llama.cpp server build `b1-161755f29` |
| Hardware | Intel Core Ultra 9 285, 64 GB RAM, NVIDIA GeForce RTX 5090 with 32 GB VRAM, driver 610.60 |
| Generation | Temperature 0, seed 20261017, reasoning disabled, 65,536-token context, 2,048 SQL output tokens, 8,192 answer output tokens |
| SQL execution | Read-only SQLite, 30-second timeout, up to 2,000 rows |
| Evaluation | Gemini Batch API, `gemini-3.1-pro-preview`, provider-default temperature. The judge received the category, question, reference answer and generated answer. |

The study used `google_gemma-4-31B-it-Q5_K_M.gguf` (SHA-256 `9f6882d4780880c96f2292c7daf5d5f18fa7e3678cecc47fc22649e93ce6f693`). The [context ablation script](run_context_ablation.py) runs the three Dynamic Context configurations on prepared inputs. The published CSVs do not include separate judgments for those three runs.

**Version notes.** For the main evaluation, we rejudged 17 test answers when updating from v2.0.3 to v2.0.5. Q999 also required a new response because the question changed. The mean latency in the main CSV is 14.53 s with that replacement. The original 514-question timing run averaged 14.52 s. The Oracle column combines judgments from the original and revised evaluations. Use the paired file to check the reported counts rather than treating it as a full v2.0.5 re-evaluation of every Oracle answer.

**Dataset credit.** IFC-Bench questions and reference answers © 2025 Sylvain Hellin, Technical University of Munich, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). We selected the official test split, reorganized the fields and added model outputs and evaluation results. The IFC model files remain subject to their individual licenses.
