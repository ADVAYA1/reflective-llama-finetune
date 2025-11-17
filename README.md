# Reflective Llama Fine-Tuning

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ADVAYA1/reflective-llama-finetune/blob/main/Fine_tuning.ipynb)

This project fine-tunes the `unsloth/Llama-3.2-3B-Instruct` model using `unsloth` and LoRA for memory-efficient training. The goal is to teach the AI to adopt a reflective, "stream-of-consciousness" style, showing its thought process before providing a final solution.

## 🚀 What This Project Does

This repository contains a single Google Colab notebook (`Fine_tuning.ipynb`) that demonstrates an end-to-end fine-tuning process:

1.  **Setup:** Installs `unsloth` and other required libraries.
2.  **Model Loading:** Loads the `unsloth/Llama-3.2-3B-Instruct` model in 4-bit precision (QLoRA) to save memory.
3.  **PEFT:** Uses `unsloth`'s `FastLanguageModel.get_peft_model` to prepare the model for LoRA (Low-Rank Adaptation) training.
4.  **Data Preparation:** Loads the `ServiceNow-AI/R1-Distill-SFT` dataset and formats it into a specific "problem, thought, solution" prompt structure.
5.  **Training:** Fine-tunes the model for a small number of steps (60) using the `SFTTrainer` from the TRL library.
6.  **Inference:** Demonstrates how to correctly format a prompt to get a reflective, stream-of-consciousness response from the newly fine-tuned model.

## 🛠️ Core Technologies

* **Model:** `unsloth/Llama-3.2-3B-Instruct`
* **Library:** `unsloth` for 2x faster, memory-efficient training
* **Technique:** QLoRA / PEFT (Parameter-Efficient Fine-Tuning)
* **Dataset:** `ServiceNow-AI/R1-Distill-SFT`
* **Trainer:** `trl.SFTTrainer`
* **Environment:** Google Colab (requires T4 GPU or similar)

## 🏎️ How to Use

1.  **Open in Colab:** Click the "Open In Colab" badge at the top of this README.
2.  **Set Runtime:** In the Colab menu, go to **Runtime** > **Change runtime type** and select **T4 GPU** (or any other available GPU).
3.  **Run All:** In the menu, go to **Runtime** > **Run all** to execute the notebook from start to finish.

## Acknowledgements

* This project is powered by the high-performance [Unsloth](https://github.com/unslothai/unsloth) library.
* The training data is from the [R1-Distill-SFT dataset](https://huggingface.co/datasets/ServiceNow-AI/R1-Distill-SFT) by ServiceNow-AI.