# Serve commands

We tested the model in Google Colab (free T4 GPU) with Unsloth. Set the runtime to **T4 GPU** first: Runtime > Change runtime type.

## Cell 1: install
```python
!pip install -q unsloth
```
If the model repository is still private, log in too (not needed once it is public):
```python
from huggingface_hub import notebook_login
notebook_login()
```

## Cell 2: download the model
```python
from huggingface_hub import snapshot_download
snapshot_download("nurinqistino/Llama-3.1-8B-triage-RaiYin", local_dir="test-model")
```

## Cell 3: load it and send messages
```python
from unsloth import FastLanguageModel

model, tokenizer = FastLanguageModel.from_pretrained("test-model", max_seq_length=4096, load_in_4bit=True)
FastLanguageModel.for_inference(model)

system = open("test-model/system_prompt.txt", encoding="utf-8").read().strip()
for text in ["My parcel never arrived and I was charged twice.",
             "Do you open on Sundays?",
             "The charger is smoking while charging."]:
    msgs = [{"role": "system", "content": system}, {"role": "user", "content": text}]
    ids = tokenizer.apply_chat_template(msgs, add_generation_prompt=True, return_tensors="pt").to(model.device)
    out = model.generate(input_ids=ids, max_new_tokens=64, do_sample=False)
    print(text, "->", tokenizer.decode(out[0][ids.shape[1]:], skip_special_tokens=True))
```

Each answer should be only a JSON record, for example:
```
{"category": "general_enquiry", "urgency": "low", "needs_human": false}
```
Use temperature 0 (`do_sample=False`) and the system prompt in `data/system_prompt.txt`.
