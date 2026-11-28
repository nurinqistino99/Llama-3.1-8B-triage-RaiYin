# Data notes

| File | What it is | Source |
|---|---|---|
| `system_prompt.txt` | The prompt used for every message, in training and in testing | Class |
| `train_raw.jsonl` | 157 labelled messages | Class data |
| `data_starter.xlsx` | 50 labelled messages and the labelling rules | Class data |
| `test_raw.jsonl` | 50 held-out messages (30 standard, 20 hard). Never trained on | Class data |
| `finalized_datasets.jsonl` | Final training set, 490 rows, chat format | Class rows plus rows we added |
| `finalized_eval_datasets.jsonl` | Our own test set, 180 rows (120 standard, 60 hard), chat format. Never trained on | Written by us |
| `eval_v1_test.jsonl` | The same 180 rows in the plain format that `auto_eval.py` reads, with a `slice` column | Written by us |

Rows we added were drafted with AI help, then checked by us against the labelling guide.
No message in the training set appears in `test_raw.jsonl` or in the 180-row evaluation set.
