# Cairo AI

**A local programming and data analysis assistant for the terminal.** Cairo uses an Ollama [Modelfile](Modelfile) to configure Llama 3.2. The project changes how the model responds without training new weights.

![Ollama](https://img.shields.io/badge/Runtime-Ollama-27243F) ![Llama 3.2](https://img.shields.io/badge/Model-Llama_3.2-5546A4) ![Context](https://img.shields.io/badge/Context-8192_tokens-196B61)

[Quick start](#quick-start) · [Try a SQL example](#try-a-sql-example) · [View the configuration](Modelfile)

![PowerShell showing the Cairo model being created and answering its first prompt](demo.png)

## Quick start

Install and start [Ollama](https://ollama.com), then run these commands in a terminal with Git installed. The first build may download the base model.

```bash
git clone https://github.com/Ashad-001/cairo-ai.git
cd cairo-ai
ollama create cairo -f Modelfile
ollama run cairo
```

The terminal is enough to get started. AnythingLLM is an optional chat interface.

## Try a SQL example

Paste this prompt into Cairo.

> My customers table has IDs 1 and 2. My orders table has customer IDs 1, 1 and 2. If I join on customer ID, why do I get three rows? Show me how to count orders per customer.

**Check the answer.** Customer 1 matches two orders and customer 2 matches one. The join produces three rows. Grouping by customer ID and counting the matching orders should return two rows with counts of 2 and 1.

## What the Modelfile controls

| Setting | Value | Purpose |
| --- | --- | --- |
| `FROM` | `llama3.2` | Selects the base model |
| `SYSTEM` | Technical assistant prompt | Requests concise help with Python, data analysis, web development and troubleshooting |
| `temperature` | `0.3` | Reduces variation between responses |
| `num_ctx` | `8192` | Requests an 8,192-token context window |

## Verify your setup

Run `ollama show cairo` to inspect the model. While Cairo is running, use `ollama ps` in another terminal to check how it is loaded. Memory use depends on hardware, model version and context length.

After editing the Modelfile, rerun the create and run commands. Check generated queries against sample data before using them on real records.
