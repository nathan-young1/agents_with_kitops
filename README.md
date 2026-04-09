# Blog Companion Repository

This repository accompanies the blog post **“KitOps v1.12.0: Native Support for AI Agents”** and contains a PDF agent skill, an OpenCode config, sample registration_form and a Jupyter notebook (`main.ipynb`) with comands and examples demonstrated in the article.

The goal of this repo is **reproducibility**: if you follow both the blog and notebook, you will be able to install the required tooling, pull the quantized model from huggingface, package it along with the agent skill and OpenCode config as a ModelKit using KitOps, upload to Jozu Hub and run the model with Jozu Rapid Inference Container (RICs).

---

## 📁 Repository Structure

```text
.
├── pdf                     # The PDF agent skill
├── .gitignore
├── README.md
├── main.ipynb              # Commands & Examples shown on the blog
├── opencode.json           # Json configuration declaring the local model
├── registration_form.pdf   # Sample to test the Agent's PDF form filling ability