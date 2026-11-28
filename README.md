# Llama-3.1-8B-triage-RaiYin

A model that sorts customer messages for an online shop in Malaysia. I fine-tuned Llama 3.1 8B Instruct with QLoRA in Unsloth Studio. Built with Llama.

Model on Hugging Face: [nurinqistino/Llama-3.1-8B-triage-RaiYin](https://huggingface.co/nurinqistino/Llama-3.1-8B-triage-RaiYin)

## What it does
You give it one customer message (English, Malay or both). It replies with only JSON:

Input:
```
My parcel never arrived and I was charged twice.
```
Output:
```json
{"category": "delivery", "urgency": "medium", "needs_human": false}
```

- `category`: delivery, refund_return, product_fault, payment_billing, account_access or general_enquiry
- `urgency`: low, medium or high
- `needs_human`: true if a person has to answer

## Results
I tested the untuned model and my model on 180 messages that I wrote myself (120 normal, 60 hard). None of them were used for training. Same prompt and temperature 0 for both. On the class test set my model got 78%.

| Model | All three correct | Category | Urgency | needs_human recall | JSON only |
|---|---|---|---|---|---|
| Llama 3.1 8B Instruct (untuned) | 25% | 79% | 40% | 95% | 73% |
| My model | 92% | 97% | 97% | 95% | 100% |

On the 60 hard cases my model got 90% and the untuned model got 18%.

The untuned model has high recall only because it says `needs_human: true` for almost everything (precision 42%, mine 92%). My 180 messages are written in the same style as my training data, so the score on new messages will probably be lower. Full report: [results/report.md](results/report.md)

## How to use it
Use `data/system_prompt.txt` as the system prompt and set temperature to 0. You need an NVIDIA GPU. I ran it on a free Colab T4, and the steps are in [serving/serve_commands.md](serving/serve_commands.md).

```bash
pip install -U huggingface_hub
hf download nurinqistino/Llama-3.1-8B-triage-RaiYin --local-dir model
```
```python
from unsloth import FastLanguageModel

model, tokenizer = FastLanguageModel.from_pretrained("model", max_seq_length=4096, load_in_4bit=True)
FastLanguageModel.for_inference(model)

messages = [
    {"role": "system", "content": open("data/system_prompt.txt", encoding="utf-8").read().strip()},
    {"role": "user", "content": "My parcel never arrived and I was charged twice."},
]
inputs = tokenizer.apply_chat_template(messages, add_generation_prompt=True, return_tensors="pt").to(model.device)
output = model.generate(input_ids=inputs, max_new_tokens=64, do_sample=False)
print(tokenizer.decode(output[0][inputs.shape[1]:], skip_special_tokens=True))
```

## Data

| Set | File | Rows |
|---|---|---|
| Training | `data/finalized_datasets.jsonl` | 490 |
| My test set | `data/finalized_eval_datasets.jsonl` | 180 |
| Class test set | `data/test_raw.jsonl` | 50 |

In the training set, urgency is low 156, medium 225, high 109. needs_human is true for 175 rows and false for 315. Most messages are English and some are Malay.

157 rows are class data (`train_raw.jsonl`). I added the rest over a few rounds. I wrote them with help from AI and then checked the labels against the labelling guide myself. I removed duplicates, checked that high urgency is always needs_human true and low is always false, and checked that no training message is in either test set. More in [data/NOTES.md](data/NOTES.md).

## Training
I used QLoRA because I only had about 500 examples and one 16 GB GPU. Full fine-tuning needs more memory and could overfit with this little data. I picked Llama 3.1 8B Instruct because it is small enough for one GPU and already follows instructions.

| Setting | Value |
|---|---|
| Base model | unsloth/Llama-3.1-8B-Instruct |
| Method | QLoRA (4-bit), Unsloth Studio |
| Epochs / steps | 3 epochs, 186 steps |
| Learning rate | 2e-4, linear |
| Batch size | 2, gradient accumulation 4 (8 in total) |
| LoRA | rank 32, alpha 32, dropout 0, all linear layers |
| Optimizer | AdamW 8-bit, weight decay 0.001 |
| Max sequence length | 2048 |
| Hardware | NVIDIA GeForce RTX 5080, 16 GB |
| Training time | <> |

Screenshots of the settings are in [config/](config/).

| Training loss | Evaluation loss |
|---|---|
| ![Training loss](assets/train_loss.png) | ![Evaluation loss](assets/eval_loss.png) |

Training loss goes from about 0.4 down to about 0.02. Evaluation loss goes from about 0.064 to about 0.015 and does not go back up, so I do not see overfitting.

To repeat it: in the Train tab of Unsloth Studio, pick `unsloth/Llama-3.1-8B-Instruct` with QLoRA, upload `data/finalized_datasets.jsonl`, use the settings above, train, then export the LoRA adapter.

## Evaluation
I ran it in Colab (T4) with `tools/auto_eval.py` and `tools/score.py` on `data/eval_v1_test.jsonl`. The predictions and report are in [results/](results/).

My model got 15 out of 180 wrong. Some examples:

| Message | Expected | Predicted | Why |
|---|---|---|---|
| My flight is in 3 days and my suitcase has not been shipped. | delivery, medium, false | delivery, high, true | Treated 3 days as urgent. The rule is 2 days |
| I cancelled my order 15 days ago and the money is not back. | refund_return, medium, true | refund_return, medium, false | Missed that 15 days is more than 14 |
| I forgot my password and I need to return a faulty hair dryer that sparks. | product_fault, high, true | account_access, high, true | Two issues, it picked the first one |

## Files
```
README.md
LICENSE
requirements.txt
assets/       training graphs
config/       training settings (screenshots)
data/         datasets and system prompt
tools/        auto_eval.py, score.py
scripts/      prepare_data.py
serving/      how to run the model in Colab
results/      predictions and reports
```

## Limitations
- It sometimes gets the 14-day refund rule and the 2-day deadline rule wrong.
- It is weakest when a message has two issues, because it can pick the wrong one.
- Only 490 training rows, so strange wording can fool it. There is less Malay than English.
- My test set is in the same style as the training data, so 92% is higher than what to expect on new messages.
- A person should always check the output. A wrong urgency could delay help for a customer with a real safety or fraud problem.

## License
- Code: MIT (see `LICENSE`)
- Model: built on Llama 3.1, under the [Llama 3.1 Community License](https://github.com/meta-llama/llama-models/blob/main/models/llama3_1/LICENSE). Built with Llama.
- Data: class data from this course. 

## Author
Nurin Qistina ([@nurinqistino99](https://github.com/nurinqistino99))