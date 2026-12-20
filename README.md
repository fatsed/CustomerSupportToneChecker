# Persian Customer Support Tone Checker

I developed this project for a university course to explore how machine learning can be used to classify the tone of Persian customer support messages.

The classifier distinguishes between polite, semi-polite and impolite messages. The project covers dataset preparation, Persian text preprocessing, model training, evaluation and a simple Gradio interface.

## Dataset

The [dataset](dataset/tone_dataset.csv) contains 300 Persian messages created for this coursework, with 100 examples in each class.

| Label | Persian | Samples |
| --- | --- | ---: |
| Polite | مودبانه | 100 |
| Semi-polite | نیمه‌مودبانه | 100 |
| Impolite | غیرمودبانه | 100 |

These are educational examples, not messages collected from real customer support conversations.

## Method and results

The text is normalized and tokenized using Persian preprocessing tools, including Hazm. TF-IDF with unigrams and bigrams is used for feature extraction.

I compared four classifiers using a stratified 80/20 train-test split. The notebook records 240 training samples and 60 test samples.

| Model | Recorded accuracy (approx.) |
| --- | ---: |
| LinearSVC | 93% |
| Logistic Regression | 93% |
| Random Forest | 88% |
| Decision Tree | 80% |

The classification report for the best model records a macro F1-score of approximately 0.93. These results are limited to the small coursework dataset and do not establish performance on real customer messages.

## Running the project

Clone the repository and install the dependencies in a Python virtual environment:

```bash
git clone https://github.com/fatsed/CustomerSupportToneChecker.git
cd CustomerSupportToneChecker
python -m venv .venv
```

Activate the environment on your operating system, then run:

```bash
python -m pip install -r requirements.txt
```

Open the notebooks in Jupyter or Google Colab. The training notebook expects the working directory to be the `notebooks/` folder inside the cloned repository; adjust the paths if necessary.

- [01_build_dataset.ipynb](notebooks/01_build_dataset.ipynb) — dataset preparation.
- [02_tone_detection_api_ui.ipynb](notebooks/02_tone_detection_api_ui.ipynb) — preprocessing, training, model comparison and the Gradio interface.

Run the cells in order. The notebook also includes an optional Hugging Face API comparison. An API key is not required for the local classifiers; keep any key private and avoid sending confidential text to external services.

The dependencies are not version-pinned, so reproducing the original notebook outputs may require compatible library versions. Only load saved model files from trusted sources.

## Project structure

```text
dataset/       Persian message dataset
models/        Saved classifiers and TF-IDF vectorizer
notebooks/     Dataset preparation, training and interface
```

## Limitations

Politeness can be subjective, especially for messages in the semi-polite category. The dataset is small, and the recorded evaluation uses only one train-test split. The notebook also ranks models using the same test split, so the best-model score should be treated as exploratory rather than an independent estimate of generalization. Sentiment and politeness are different tasks; the optional Hugging Face sentiment comparison is not a validated tone classifier. The demo stores the optional API key in process-wide state and should only be used in a private, single-user session. Do not expose it as a shared service.

This project is intended for learning, not automated moderation or decisions about customers.

Licensed under the [MIT License](LICENSE).
