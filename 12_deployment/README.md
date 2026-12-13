[← 11 · Error analysis](../11_error-analysis/)

# 12 · Deployment

Hassan built the web app for this project: paste a German text, click **Detect**, and the app says whether it is human-written, AI-generated or AI-assisted. Longer texts are checked part by part, and each part is coloured by its most likely origin, so a text that mixes human and AI writing shows where the parts are.

<img src="https://raw.githubusercontent.com/HassanHijaze/german-ai-text-detector-from-scratch/main/assets/demo.gif" alt="Demo of the web app: a German text is pasted, and its parts are coloured as human, AI-assisted or AI-generated" width="720">

- **Code and full description:** [Hassan's step 11 · Deployment](https://github.com/HassanHijaze/german-ai-text-detector-from-scratch/tree/main/11_deployment)
- **Model:** [HassanHijazi/german-ai-text-mmbert-base](https://huggingface.co/HassanHijazi/german-ai-text-mmbert-base), the most robust model on texts from unseen sources ([09 · Model comparison](../09_model-comparison/))
- **Runs as:** a Gradio app in a Docker container, on the CPU, no GPU needed

## How to run

Requires [Docker](https://www.docker.com/products/docker-desktop/).

```bash
git clone https://github.com/HassanHijaze/german-ai-text-detector-from-scratch
cd german-ai-text-detector-from-scratch/11_deployment
docker build -t german-ai-text-detector .
docker run -p 7860:7860 german-ai-text-detector
```

Then open **http://localhost:7860**.

---

[← 11 · Error analysis](../11_error-analysis/) -- [Back to overview →](../)
