# Phishing URL Detector

Educational Python machine-learning project using engineered URL features with Random Forest and a character-level convolutional neural network (PyTorch). Includes model training, evaluation, a FastAPI prediction endpoint and a Streamlit interface.

## Local setup

1. Create and activate a virtual environment, then install `pip install -r requirements.txt`.
2. Review the included labeled CSV dataset in `data/raw/`; it contains URLs for classification, not links to visit.
3. Create a `models/` directory and train the models using `python -m src.train_rf --data data/raw/phishing.csv` and `python -m src.train_cnn_torch_debug`.
4. Check that `models/rf_model.joblib` and `models/cnn_best_torch.pt` exist and match the model vocabulary configuration. Run `python -m uvicorn api:app --host 127.0.0.1 --port 8000` for the API, or `streamlit run app.py` for the interface.

Model artifacts are not in the repository; training and inference were not rerun during the documentation update. The URL prediction is an educational estimate, not proof of safety. The Streamlit reachability check makes outbound requests: keep it local; do not expose it to untrusted input without SSRF safeguards and security review.

[Related Chrome extension](https://github.com/gowda22/Website-Authentication-extension-).
