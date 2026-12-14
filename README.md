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

We evaluated BIBIM on the split tset of; [IFC-Bench v2 dataset on Hugging Face](https://huggingface.co/datasets/sylvainHellin/ifc-bench). Models and questions could be found here

### Question-level results

| File | Scope | Contents |
|---|---|---|
| [main_514.csv](results/main_514.csv) | All 514 test questions | Question, reference answer, selected View groups, generated SQL, execution status, SQL input tokens, final answer, judgment, four criterion ratings, judge rationale, latency and evidence scope |
| [oracle_377.csv](results/oracle_377.csv) | 377 questions answerable through the semantic Views | Top-3 coverage, View groups and paired final-answer verdicts for Top-3 and revised Oracle selection (Table 11) |

**Main evaluation.** Final-answer accuracy was **231/514 (44.94%)**. All four criteria had to be rated Yes. The denominator includes 229 incorrect answers, 47 abstentions and 7 generation errors. SQL executed on 486 questions, including one truncated result.


### Experimental settings

| Component | Study configuration |
|---|---|
| Pipeline | BIBIM 3.4.7.1, single pass, Top-3 View groups, names-only routing, column statistics, no SQL rewrites |
| Model | Gemma 4 31B IT, Q5_K_M GGUF, shared by the Router, SQL Generator and Answer Generator |
| Runtime | Windows 11, Python 3.12.14, SQLite 3.53.1, IfcOpenShell 0.8.5, llama.cpp server build `b1-161755f29` |
| Hardware | Intel Core Ultra 9 285, 64 GB RAM, NVIDIA GeForce RTX 5090 with 32 GB VRAM, driver 610.60 |
| SQL execution | Read-only SQLite, 30-second timeout, up to 2,000 rows |
| Evaluation | Gemini Batch API, `gemini-3.1-pro-preview`, provider-default temperature. The judge received the category, question, reference answer and generated answer. |

The study used `google_gemma-4-31B-it-Q5_K_M.gguf` (SHA-256 `9f6882d4780880c96f2292c7daf5d5f18fa7e3678cecc47fc22649e93ce6f693`). The [context ablation script](run_context_ablation.py) runs the three Dynamic Context configurations on prepared inputs. The published CSVs do not include separate judgments for those three runs.

**Dataset credit.** IFC-Bench questions and reference answers © 2025 Sylvain Hellin, Technical University of Munich, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). We selected the official test split, reorganized the fields and added model outputs and evaluation results. The IFC model files remain subject to their individual licenses.
