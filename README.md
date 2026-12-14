# Cairo AI Assistant
![Cairo AI Demo](demo.png)
Cairo runs Llama 3.2 locally through Ollama for programming and data analysis questions. The terminal setup below works without AnythingLLM, which provides an optional chat interface.

## What the configuration changes

The [Modelfile](Modelfile) sets a system prompt for concise technical answers, a temperature of 0.3 and an 8,192-token context window. This is a configuration of an existing model. It does not train new weights.

Try asking Cairo to explain why a SQL join might duplicate rows, then ask for a small example you can verify by hand.

## Setup Instructions

1. Install [Ollama](https://ollama.com).

2. Clone this repository:
```bash
git clone https://github.com/Ashad-001/cairo-ai.git
cd cairo-ai
```

3. Start Ollama, then build the local Cairo model:
```bash
ollama create cairo -f Modelfile
```

4. Run Cairo:
```bash
ollama run cairo
```

## Check the local setup

Run `ollama show cairo` to inspect the model. While Cairo is running, use `ollama ps` in another terminal to check how it is loaded. Memory use depends on hardware, model version and context length.
