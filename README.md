# Gold Tracker

A small Flask dashboard that shows the current gold price in Pakistan (PKR per tola) from several public sources side by side.

On each refresh the server reads Business Recorder, the Dawn business feed and Hamariweb. For the news sources, a question-answering model from Hugging Face picks the price out of the article text, and values outside a realistic range are dropped.

**Stack:** Python, Flask, Beautiful Soup, Hugging Face Transformers, PyTorch

## Run it

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows; on Linux or macOS: source .venv/bin/activate
pip install -r requirements.txt
python app.py                   # http://localhost:5000
```

The model is downloaded on the first start.

## License

You're welcome to read the code and learn from it. If you'd like to use it in your own project, please send me a message first. I'm happy to hear from you. The details are in the [LICENSE](LICENSE) file.
