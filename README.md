# 🤗 Hugging Face Tasks Portfolio

A collection of small, focused notebooks exploring open-source models from the
[Hugging Face](https://huggingface.co/) ecosystem across **NLP**, **audio**, and
**computer vision** — built with the `transformers`, `datasets`, and `gradio`
libraries.

Each notebook is self-contained: it loads a pretrained model, runs it on a sample
input, and (where it makes sense) wraps it in a tiny [Gradio](https://www.gradio.app/)
demo app.

> Replace `YOUR_USERNAME` below with your actual GitHub username/repo path once this
> is pushed, so the "Open in Colab" badges work.

## 📒 Notebooks

| # | Notebook | Task | Model | Open in Colab |
|---|----------|------|-------|----------------|
| 01 | [Chatbot](notebooks/01_text_generation_chatbot.ipynb) | Conversational text generation | `facebook/blenderbot-400M-distill` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/huggingface-tasks-portfolio/blob/main/notebooks/01_text_generation_chatbot.ipynb) |
| 02 | [Machine Translation](notebooks/02_machine_translation.ipynb) | Translation (200+ languages) | `facebook/nllb-200-distilled-600M` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/huggingface-tasks-portfolio/blob/main/notebooks/02_machine_translation.ipynb) |
| 03 | [Zero-Shot Audio Classification](notebooks/03_zero_shot_audio_classification.ipynb) | Audio classification | `laion/clap-htsat-unfused` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/huggingface-tasks-portfolio/blob/main/notebooks/03_zero_shot_audio_classification.ipynb) |
| 04 | [Speech Recognition App](notebooks/04_automatic_speech_recognition.ipynb) | Automatic speech recognition | `distil-whisper/distil-small.en` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/huggingface-tasks-portfolio/blob/main/notebooks/04_automatic_speech_recognition.ipynb) |
| 05 | [Text-to-Speech](notebooks/05_text_to_speech.ipynb) | Text to speech (English + Arabic) | `gTTS`, `MBZUAI/speecht5_tts_clartts_ar` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/huggingface-tasks-portfolio/blob/main/notebooks/05_text_to_speech.ipynb) |
| 06 | [Zero-Shot Image Classification](notebooks/06_zero_shot_image_classification.ipynb) | Image classification | `openai/clip-vit-large-patch14` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/huggingface-tasks-portfolio/blob/main/notebooks/06_zero_shot_image_classification.ipynb) |
| 07 | [Image Segmentation](notebooks/07_image_segmentation_sam.ipynb) | Mask / image segmentation | `facebook/sam-vit-huge`, `Zigeng/SlimSAM-uniform-77` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/huggingface-tasks-portfolio/blob/main/notebooks/07_image_segmentation_sam.ipynb) |
| 08 | [Object Detection App](notebooks/08_object_detection.ipynb) | Object detection | `facebook/detr-resnet-50` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/huggingface-tasks-portfolio/blob/main/notebooks/08_object_detection.ipynb) |
| 09 | [Depth Estimation](notebooks/09_depth_estimation.ipynb) | Monocular depth estimation | `Intel/dpt-hybrid-midas` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/huggingface-tasks-portfolio/blob/main/notebooks/09_depth_estimation.ipynb) |
| 10 | [Visual Question Answering](notebooks/10_visual_question_answering.ipynb) | Visual question answering | `Salesforce/blip-vqa-base` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/huggingface-tasks-portfolio/blob/main/notebooks/10_visual_question_answering.ipynb) |
| 11 | [Image Captioning](notebooks/11_image_captioning.ipynb) | Image-to-text captioning | `Salesforce/blip-image-captioning-base` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/huggingface-tasks-portfolio/blob/main/notebooks/11_image_captioning.ipynb) |
| 12 | [Image-Text Matching](notebooks/12_image_text_matching.ipynb) | Image-text matching | `Salesforce/blip-itm-base-coco` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/huggingface-tasks-portfolio/blob/main/notebooks/12_image_text_matching.ipynb) |

**Covered domains:** 🗣️ NLP (text generation, translation) · 🎧 Audio (classification,
speech recognition, speech synthesis) · 🖼️ Vision (classification, segmentation,
detection, depth, captioning, VQA, image-text matching).

## 🚀 Getting started

### Option 1 — Google Colab (recommended, no setup)
Click any "Open in Colab" badge above. Colab gives you a free GPU runtime, which a
few notebooks (segmentation, ASR, object detection) benefit from.

### Option 2 — Run locally
```bash
git clone https://github.com/YOUR_USERNAME/huggingface-tasks-portfolio.git
cd huggingface-tasks-portfolio

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install -r requirements.txt

jupyter notebook notebooks/
```

Each notebook also has its own `!pip install ...` cell at the top, so you can run a
single notebook on Colab without installing anything else first.

## 📁 Repository structure

```
huggingface-tasks-portfolio/
├── README.md
├── requirements.txt
├── .gitignore
└── notebooks/
    ├── 01_text_generation_chatbot.ipynb
    ├── 02_machine_translation.ipynb
    ├── 03_zero_shot_audio_classification.ipynb
    ├── 04_automatic_speech_recognition.ipynb
    ├── 05_text_to_speech.ipynb
    ├── 06_zero_shot_image_classification.ipynb
    ├── 07_image_segmentation_sam.ipynb
    ├── 08_object_detection.ipynb
    ├── 09_depth_estimation.ipynb
    ├── 10_visual_question_answering.ipynb
    ├── 11_image_captioning.ipynb
    └── 12_image_text_matching.ipynb
```

## 🧠 What's inside each notebook

- A short markdown intro explaining the **task type** and **model** used, with a link
  to its Hugging Face model card.
- A minimal, runnable pipeline — load model → run on sample input → see the result.
- Where relevant, a small **Gradio** app so the model can be tried interactively
  (microphone input, image upload, etc.).
- Sample images are pulled from a public COCO URL, and sample audio/text comes from
  public Hugging Face datasets, so every notebook runs out of the box without you
  needing to upload your own files. Swap in your own image/audio any time by changing
  the `IMAGE_URL` / dataset cell.

## ⚙️ Notes & requirements

- **GPU recommended** for: automatic mask generation (`07_image_segmentation_sam`,
  `sam-vit-huge`), speech recognition, and object detection — these will also run on
  CPU, just more slowly.
- Models are downloaded from the Hugging Face Hub the first time you run a cell, so
  you'll need an internet connection (no API key required for these public models).
- Built while learning to use open-source models with the `transformers` library —
  shared here as a reference / portfolio of hands-on examples across modalities.

## 📄 License

This project is licensed under the [MIT License](LICENSE) — feel free to use, modify,
and learn from it.

## 🙏 Acknowledgments

- [Hugging Face](https://huggingface.co/) for `transformers`, `datasets`, and the
  open model hub.
- The model authors credited in each notebook (Meta AI, OpenAI, Salesforce, Intel,
  LAION, MBZUAI, and others).
- [Gradio](https://www.gradio.app/) for the quick interactive demo UIs.
