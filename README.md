# Text Summarization Using T5 Transformer

A simple text summarization application built using a fine-tuned T5 Transformer model. Users can enter or paste a conversation, and the application generates a concise summary.

## Project Overview

This project uses a pretrained T5 model fine-tuned for dialogue summarization. It uses FastAPI for the backend and HTML, CSS, and JavaScript for the user interface.

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- T5 Transformer
- FastAPI
- HTML, CSS, JavaScript

## How It Works

1. Enter or paste a conversation into the text area.
2. Click the **Summarize** button.
3. The input is sent to the FastAPI backend.
4. The T5 model processes the conversation and generates a summary.
5. The generated summary is displayed on the webpage.

## Project Structure

```text
Text-Summarizer-Using-T5/
│
├── app.py
├── templates/
│   └── index.html
└── README.md
```

## Setup and Installation

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Text-Summarizer-Using-T5
```

**2. Install the required libraries**

```bash
pip install fastapi uvicorn torch transformers sentencepiece jinja2
```

**3. Add the trained model**

Place your fine-tuned model files inside a folder named `saved_summary_model` in the project directory.

The folder should contain the model weights and tokenizer/configuration files required by Hugging Face Transformers.

**4. Run the application**

```bash
python -m uvicorn app:app --reload
```

**5. Open the application**

Visit:

```text
http://127.0.0.1:8000/
```

## Note

The fine-tuned model files are not included in this repository. The model must be available locally in the `saved_summary_model` folder before running the application.

This project currently runs locally and is not publicly hosted.

## Author

Mohammed Murtuza Ali
