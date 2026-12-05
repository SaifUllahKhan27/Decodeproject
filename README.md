# DecodeLabs Python Projects

Three Python exercises from my DecodeLabs AI training.

| Project | What it does |
| --- | --- |
| [Rule-based chatbot](Decode%20Chatbot%20project%201.py) | Responds to a small set of greetings and questions. Type `quit` to exit. |
| [Iris classifier](project%202.py) | Trains a k-nearest neighbors classifier on the Iris dataset and prints a confusion matrix, classification report, and weighted F1 score. |
| [Career path recommender](project%203%20decode%20lab.py) | Uses TF-IDF and cosine similarity to rank six predefined job roles against a sample skills list. Edit `user_skills` in the script to try another profile. |

## Run on Ubuntu

From the repository directory, run the chatbot with Python 3.

```bash
python3 "Decode Chatbot project 1.py"
```

The classifier uses scikit-learn. The recommender uses scikit-learn and pandas.

```bash
sudo apt install python3-venv
python3 -m venv .venv
source .venv/bin/activate
python -m pip install scikit-learn pandas
python "project 2.py"
python "project 3 decode lab.py"
```
