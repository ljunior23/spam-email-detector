# Spam Email Detector

A small educational project that detects spam messages using a simple NLP pipeline and a Logistic Regression model implemented in a Jupyter notebook.

**Project files**
- `spam_emial_detector.ipynb` — main Jupyter notebook containing data loading, preprocessing, model training, evaluation, and a test example.
- `spam.csv` — dataset (originally from the SMS Spam Collection). Keep this file in the same folder as the notebook.

**Overview**
This notebook demonstrates a pipeline to preprocess text messages, extract TF-IDF features, and train a Logistic Regression classifier to detect spam vs ham messages. NLTK is used for stopwords and stemming.

**Dependencies**
The notebook uses the following Python packages (example `requirements.txt`):

```
pandas
nltk
scikit-learn
```

You can install them with:

```powershell
python -m venv .venv; .\.venv\Scripts\Activate.ps1; pip install -r requirements.txt
```

Note: The notebook itself calls `nltk.download('stopwords')` to ensure stopwords are available. If running outside the notebook, you can run:

```python
import nltk
nltk.download('stopwords')
```

**How to run**
1. Open PowerShell and create/activate a virtual environment (optional but recommended):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

2. Launch Jupyter Notebook or JupyterLab in the project folder:

```powershell
jupyter notebook
```

3. Open `spam_emial_detector.ipynb` and run the cells in order. The notebook will:
- load `spam.csv`
- preprocess messages (remove non-word chars, lowercase, remove stopwords, stemming)
- extract TF-IDF features (max_features=3000)
- train a Logistic Regression model
- evaluate and show a sample prediction

**Quick test**
Inside the notebook there is a function `predict_spam(message)` — use it to test custom messages. Example message used in the notebook:

> "Congratulations! You've won a $1,000 Walmart gift card. Click here to claim your prize."

**Notes & tips**
- The notebook currently downloads NLTK stopwords at runtime. If you run headless or offline, pre-download NLTK data first.
- The dataset has columns `v1` and `v2` originally — the notebook renames them to `label` and `message`.
- The notebook uses a small TF-IDF feature set and a simple model for demonstration; you can improve performance by tuning preprocessing, increasing features, or using other models.

**License**
This is a small demo for learning and experimentation. Adapt and reuse as you like.
