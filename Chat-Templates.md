**Languages:** [简体中文](Chat-Templates-zh-CN) · [繁體中文](Chat-Templates-zh-TW)

# Chat Templates

How Shimmy formats conversations for each model family, what stop tokens it uses, and how to override them.

---

## What Is a Chat Template?

A chat template transforms a structured conversation (system prompt + messages with roles) into the raw text string the model actually receives as input. Language models are text predictors — they don't natively understand "roles." The template encodes that structure in whatever token format the model was fine-tuned to expect.

Wrong template → the model sees a prompt format it wasn't trained on → degraded or broken output.

---

## Auto-Detection

Shimmy automatically selects a template based on the model name:

```
if name contains "llama-3", "llama3", "meta-llama-3" → Llama3 template
else → ChatML (default)
```

---

## Supported Templates

### ChatML (Default)

Used by: TinyLlama, Phi-2, Gemma-2, StarCoder2, Qwen2, Mistral, and all unrecognized models.

**Format:**
```
<|im_start|>system
{system_prompt}<|im_end|>
<|im_start|>user
{user_message}<|im_end|>
<|im_start|>assistant
{assistant_response}<|im_end|>
<|im_start|>user
{next_user_message}<|im_end|>
<|im_start|>assistant
```

**Stop tokens:** `<|im_end|>`, `<|im_start|>`

**Example:**
```
<|im_start|>system
You are a helpful coding assistant.<|im_end|>
<|im_start|>user
Write a function to reverse a string in Python.<|im_end|>
<|im_start|>assistant
def reverse_string(s):
    return s[::-1]<|im_end|>
```

---

### Llama3

Used by: Llama-3.x models (`meta-llama/Llama-3.x-...`).

**Format:**
```
<|begin_of_text|>
<|start_header_id|>system<|end_header_id|>

{system_prompt}<|eot_id|>
<|start_header_id|>user<|end_header_id|>

{user_message}<|eot_id|>
<|start_header_id|>assistant<|end_header_id|>

{assistant_response}<|eot_id|>
```

**Stop tokens:** `<|eot_id|>`, `<|end_of_text|>`

**Example:**
```
<|begin_of_text|>
<|start_header_id|>system<|end_header_id|>

You are a concise assistant.<|eot_id|>
<|start_header_id|>user<|end_header_id|>

What is Rust?<|eot_id|>
<|start_header_id|>assistant<|end_header_id|>

Rust is a systems programming language focused on safety and performance.<|eot_id|>
```

---

## Template by Model

| Model | Template |
|---|---|
| TinyLlama-1.1B-Chat | ChatML |
| Llama-3.2-1B/3B-Instruct | Llama3 |
| phi-2 | ChatML |
| gemma-2-2b-it | ChatML |
| starcoder2-3b | ChatML |
| gpt2 | ChatML |

---

## System Prompt Behavior

| Template | System prompt supported |
|---|---|
| ChatML | ✅ First message with `role: system` |
| Llama3 | ✅ First `system` header block |

If no system message is provided, the template omits the system block entirely — the model sees only user/assistant turns.

---

## Overriding Templates

If Shimmy detects the wrong template for a model, you can override per-request via the `template` field:

```json
{
  "model": "my-custom-model",
  "template": "chatml",
  "messages": [...]
}
```

Valid values: `chatml`, `llama3`

---

## Debugging Template Issues

If the model produces repetitive, incoherent, or hallucinated output immediately after the first token:

1. Check startup logs for the detected template: `[ARCH_REGISTRY] template=chatml`
2. Try the other template via the `template` override field
3. If still broken, check `[PREFILL_SANITY]` in logs — a perplexity estimate above 500 suggests a mismatch between the model and the template or quantization type
