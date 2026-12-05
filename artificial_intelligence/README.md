- [Links](#links)
  * [People](#people)
  * [Courses](#courses)
  * [Services](#services)
    + [Google Gemini](#google-gemini)
    + [GitHub Copilot](#github-copilot)
  * [Tools](#tools)
- [Concepts](#concepts)
  * [Generative AI](#generative-ai)
    + [Tools](#tools-1)
    + [General concepts](#general-concepts)
    + [Retrieval augmented generation (RAG)](#retrieval-augmented-generation-rag)
    + [Tricks with LLM](#tricks-with-llm)
- [Machine Learning](#machine-learning)
  * [Links](#links-1)
- [Tools](#tools-2)
  * [opencode](#opencode)
  * [Continue](#continue)
  * [yt-dlp](#yt-dlp)
  * [whisper](#whisper)
    + [Links](#links-2)
    + [Commands](#commands)
  * [tts](#tts)
    + [Links](#links-3)
    + [Commands](#commands-1)
  * [easyocr](#easyocr)
    + [Links](#links-4)
    + [Commands](#commands-2)
  * [pdftotext](#pdftotext)
  * [Jupyter Notebook](#jupyter-notebook)
    + [Installation](#installation)
    + [Start notebook management interface](#start-notebook-management-interface)
    + [Alernative tools](#alernative-tools)
  * [Stable-diffusion](#stable-diffusion)
    + [Installation](#installation-1)
    + [To download model files](#to-download-model-files)
    + [Models](#models)
    + [Commands](#commands-3)
- [Use of AI](#use-of-ai)
____

# Links

## People

- [Sam Witteveen](https://www.youtube.com/@samwitteveenai)
- [Matt Williams](https://www.youtube.com/@technovangelist)

## Courses

- [MIT Computer Science Class 6.S184: Generative AI with Stochastic Differential
  Equations](https://www.youtube.com/watch?v=GCoP2w-Cqtg&list=PL57nT7tSGAAUDnli1LhTOoCxlEPGS19vH)
- [Stanford CS229: Machine
  Learning](https://www.youtube.com/watch?v=jGwO_UgTS7I&list=PLoROMvodv4rMiGQp3WXShtMGgzqpfVfbU)

## Services

- [Ai2 Playground](https://playground.allenai.org/)
- [Ai2 OpenScholar](https://openscholar.allen.ai/)
- [Julius AI](https://juliusai.com/) - analysing structured data and answering
  questions using generative AI
- [bolt](https://bolt.new/) - generate apps using generative AI
- [n8n](https://n8n.io/) - workflow automation tool
- [weaviate](https://weaviate.io/) - vector search engine
- [Common Voice](https://commonvoice.mozilla.org/en) - a service for sharing,
  creating and curating text and speech datasets
  * it is a source of data set
- [Garfield.Law](https://www.garfield.law/) - AI law firm regulated by the
  Solicitors Regulation Authority (SRA) for recovering unpaid invoices of up
  to £10,000 through the small claims court
  * England and Wales only (not US)
- [Graphite](https://graphite.com/) - code review platform for GitHub built
  around stacked pull requests
  * `gt` CLI to create, submit and restack stacks of small pull requests
  * AI reviews, an agent on the PR page to fix CI failures, PR inbox,
    stack-aware merge queue and CI optimizer
  * free for personal repositories; paid per user for organisations

### Google Gemini

- API key can be obrained from [Get API key in AI
  Studio](https://ai.google.dev/gemini-api/docs/api-key)
- [AI Studio keys](https://aistudio.google.com/api-keys)
- [AI Studio spend](https://aistudio.google.com/spend)
- [AI Studio pricing](https://aistudio.google.com/docs/pricing)
- [Settings page](https://gemini.google.com/saved-info)
- [published links](https://gemini.google.com/sharing)
- [google-gemini/proxy-to-gemini
  quickstart](https://github.com/google-gemini/proxy-to-gemini/blob/main/docs/quickstart.md)
  * a Docker proxy exposing Gemini models through OpenAI-compatible
    (`/v1/chat/completions`, `/v1/embeddings`) and Ollama-compatible APIs
  * deprecated for the OpenAI case as Gemini API now supports OpenAI
    compatibility natively; still useful for Ollama-only tools

### GitHub Copilot

- [pricing tables](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing#pricing-tables)

## Tools

- [mergestat/scribe](https://github.com/mergestat/scribe) - a CLI tool for
  translating natural language prompts into SQL queries using the OpenAI API
- [LLM Visualization](https://bbycroft.net/llm)

# Concepts

## Generative AI

### Tools

- [ollama](./ollama.md)
- [langchain](./langchain.md)
- [stable-diffusion](./stable-diffusion.md)

### General concepts

- [Embedding models](https://ollama.com/blog/embedding-models)
  * embedding models, making it possible to build RAG applications that combine
    text prompts with existing documents or other data
  * embedding models are models that are trained specifically to generate vector
    embeddings: long arrays of numbers that represent semantic meaning for
    a given sequence of text
    + the resulting vector embedding arrays can then be stored in a database,
      which will compare them as a way to search for data that is similar in
      meaning.
  * examples
    * [alexhokl/ollama-rag](https://github.com/alexhokl/ollama-rag)
    * [Local RAG agent with llama3 using
      LangChain](https://github.com/langchain-ai/langgraph/blob/main/examples/rag/langgraph_rag_agent_llama3_local.ipynb)

### Retrieval augmented generation (RAG)

- advanced features
  * a search step to retrieve documents from vector database or a web search
    + put the documents into the prompt with the question
    + vector database can be something like Chroma or PostgreSQL with
      extension [pgvector](https://github.com/pgvector/pgvector) or
      extension [pgai](https://github.com/timescale/pgai)
  * re-ranking the sourced documents
  * query re-writing
    + re-writing the question using a generative language model to find the
      query to be used
    + example
      + re-writing "We have an essay due tomorrow. We have to write about some animal.
        I love penguins. I could write about them. I could also write about
        dolphins. Are they animals? Maybe. Let's do dolphins. Where do they live
        for example?" to "Where do dolphins live?"
  * multi-query
    + create seperate sets of results and documents; then pass it to LLM
    + example
      + "Compare the results of NVIDIA in 2020 and 2023" to "What was NVIDIA's
        revenue in 2020?" and "What was NVIDIA's revenue in 2023?"
  * grounded generation
    + citing the source of the information in the generated text

### Tricks with LLM

- instead of asking a direct question of selecting the best option, one can ask
  a model to ask the user with a list of yes/no questions to help narrowing the
  possible criteria
- to avoid hallucination, one can ask a model to give chain-of-thought, or to
  give one step at a time, to help breaking down a complex idea
- to avoid a model giving a too generic answer, one can specify the model a role
  (to be some kind of expert)

# Machine Learning

## Links

- [Deep learning](./deep-learning.md)
- [Learning Machine Learning](https://cloud.google.com/products/ai/ml-comic-1/)
  - explains what is machine learning
- [Hugging Face](https://huggingface.co/)
  - a model hub
- [Standford CS229: Machine Learning by Andrew Ng](https://www.youtube.com/watch?v=jGwO_UgTS7I&list=PLoROMvodv4rMiGQp3WXShtMGgzqpfVfbU)
  - a lecture series on machine learning
- [MediaPipe](https://ai.google.dev/edge/mediapipe/solutions/guide)
  * [MediaPipe Studio](https://mediapipe-studio.webapps.google.com/home)
- [Machine Learning Crash Course from
  Google](https://developers.google.com/machine-learning/crash-course/)

# Tools

## opencode

- `opencode agent create` to create a primary agent or sub-agent
- `opencode web` to open the web interface of opencode

## Continue

- [site](https://www.continue.dev/)
- [supported models](https://docs.continue.dev/chat/model-setup) and it supports
  Ollama; it supports Visual Studio Code and JetBrains IDEs
- [config.json](https://docs.continue.dev/reference/)

## yt-dlp

##### To download a soundtrack of a video

```sh
yt-dlp --extract-audio --audio-format mp3 https://www.youtube.com/watch?v=wq9p6Y8RPEs
```

## whisper

### Links

- [Whisper](https://github.com/openai/whisper)

### Commands

##### To install

```sh
pip install git+https://github.com/openai/whisper.git
pip install setuptools-rust
```

##### To transcribe an audio

```sh
whisper --model medium test_voice.mp3
```

##### To transcribe and translate with a specified model

```sh
whisper --model medium --task translate test_voice.m4a
```

## tts

### Links

- [TTS](https://github.com/coqui-ai/TTS)

### Commands

##### To generate speech with the default model

```sh
tts --text "This is a test" --out_path test.wav
```

##### To list available models

```sh
tts --list_models
```

## easyocr

### Links

- [EasyOCR](https://github.com/JaidedAI/EasyOCR)
- [documentation](https://www.jaided.ai/easyocr/)

### Commands

##### To perform OCR with English

```sh
easyocr -l en -f image.jpg --detail=0 --gpu=True
```

or with detail of coordinates of text locations

```sh
easyocr -l en -f image.jpg --detail=1 --gpu=True
```

## pdftotext

- [poppler](https://poppler.freedesktop.org/)
- [pdftotext-go](https://github.com/heussd/pdftotext-go)

## Jupyter Notebook

### Installation

```sh
pip install jupyterlab
```

### Start notebook management interface

```sh
jupyter lab
```

### Alernative tools

- [zasper](https://zasper.io/)

## Stable-diffusion

### Installation

```sh
git clone --recursive https://github.com/leejet/stable-diffusion.cpp
cd stable-diffusion.cpp
mkdir build
cd build
cmake ..
cmake --build . --config Release
cp ./bin/sd $HOME/.local/bin/sdcpp
mkdir $HOME/.local/share/stable-diffusion
```

### To download model files

```sh
curl -o $HOME/.local/share/Stable-diffusion/sd-v1-4.ckpt -sSL https://huggingface.co/CompVis/stable-diffusion-v-1-4-original/resolve/main/sd-v1-4.ckpt
curl -o $HOME/.local/share/Stable-diffusion/v1-5-pruned-emaonly.safetensors -sSL https://huggingface.co/runwayml/stable-diffusion-v1-5/resolve/main/v1-5-pruned-emaonly.safetensors
curl -o $HOME/.local/share/Stable-diffusion/v2-1_768-nonema-pruned.safetensors -sSL https://huggingface.co/stabilityai/stable-diffusion-2-1/resolve/main/v2-1_768-nonema-pruned.safetensors
```

### Models

- [version 3](https://huggingface.co/stabilityai/stable-diffusion-3-medium)

### Commands

##### To generate with a specified model

```sh
sdcpp -m $HOME/.local/share/Stable-diffusion/sd-v1-4.ckpt -p 'a lovely cat'
```

This output file with default name `output.png`.

##### To generate with a specified model file with a specified output file name

```sh
sdcpp -m $HOME/.local/share/Stable-diffusion/v2-1_768-nonema-pruned.safetensors
-p 'a lovely cat' -o a_lovely_cat.png
```

# Use of AI

- references
  - [Guidelines for Respectful Use of
    AI](https://skamille.medium.com/guidelines-for-respectful-use-of-ai-affcc85d7072)
  - [AI Coding Assistants (Linux
    kernel)](https://github.com/torvalds/linux/blob/master/Documentation/process/coding-assistants.rst)
- basic principles
  * do not ask someone to read or review what you have not read or reviewed
    yourself
    + to avoid putting a huge validation tax onto teammates
    + reviewers otherwise have to trust both the prompt and that AI understood
      the context and problem well enough
    + a loop of AI generation, AI review and AI fixes is fine, as long as a
      human reviews it before asking others to review
    + read generated documents thoroughly before sending
      - context in your head while prompting may not appear in the document
      - answers that make sense one at a time may not make a good document
    + be able to explain and discuss the concepts of what you send
      - if not, state that it is AI-generated and that you do not understand
        the space yet
  * shorter is better
    + AI output tends to be long-winded (tutorial-like code, 10-20 page
      documents that should be 3, walls of text in chat or mail)
    + break big changes into smaller pull requests instead of one-shotting them
    + test for code: could you debug it at 3am with no AI tools, from the PR
      context and the change alone
    + put a summary of the important points up-front in long documents
      - if readers would ask AI to summarise it, do that work before sending
    + if a text exchange keeps getting longer, have a call or meeting instead
  * AI follows the same process as humans
    + the same development process, coding style and pull request guidelines
      apply to AI-assisted work
  * a human is accountable for every AI contribution
    + the human submitter reviews all generated code and takes full
      responsibility for the change
