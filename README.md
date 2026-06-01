# 💬 Simple AI Chatbot

A lightweight, rule-based conversational chatbot built with **Python**, **NLTK**, and **scikit-learn**, featuring an interactive web interface powered by **Streamlit**.

---

## 🖼️ Demo

> Ask the bot to greet you, tell its name, explain its capabilities, or just say bye!

| User Input | Bot Response | Method |
|---|---|---|
| `Hello!` | Hi there! Ask me anything. | keyword |
| `What is your name?` | I'm ChatBot, a simple rule-based assistant. | tfidf |
| `Who made you?` | I was built as a learning project using Python, NLTK, and scikit-learn. | keyword |
| `What's the weather?` | I don't have live weather data — try a weather app! | keyword |
| `asdfghjkl` | I'm not sure I understand. Could you rephrase that? | fallback |

---

## 🚀 Features

- 🔤 **Text Preprocessing** — Tokenization and lemmatization using NLTK
- 🔑 **Keyword Matching** — Fast Jaccard-style overlap scoring
- 📐 **TF-IDF Cosine Similarity** — Semantic pattern matching with scikit-learn
- 🔄 **Two-Stage Pipeline** — Keywords first, TF-IDF as fallback, then graceful fallback response
- 🎲 **Randomized Responses** — Multiple responses per intent for a natural feel
- 🖥️ **Streamlit UI** — Clean chat interface with intent + method metadata display

---

## 🗂️ Project Structure

```
simple-ai-chatbot/
├── app.py            # Streamlit front-end
├── chatbot.py        # Core ChatBot class
├── intents.py        # Intent corpus (patterns, keywords, responses)
├── matcher.py        # Keyword + TF-IDF matching logic
├── preprocessor.py   # NLTK tokenizer + lemmatizer
├── requirements.txt  # Python dependencies
└── README.md         # Project documentation
```

---

## ⚙️ How It Works

```
User Input
    │
    ▼
[preprocessor.py]  ──  Lowercase → Remove punctuation → Tokenize → Lemmatize
    │
    ▼
[matcher.py] Stage 1  ──  Keyword overlap score ≥ 0.35? → Return intent
    │  (if no match)
    ▼
[matcher.py] Stage 2  ──  TF-IDF cosine similarity ≥ 0.25? → Return intent
    │  (if no match)
    ▼
[matcher.py] Fallback  ──  Return fallback intent
    │
    ▼
[chatbot.py]  ──  Pick random response from matched intent
    │
    ▼
[app.py]  ──  Display response + intent tag + method in Streamlit UI
```

---

## 🧠 Intent Categories

| Tag | Example Patterns |
|---|---|
| `greeting` | hello, hi, good morning, hey |
| `farewell` | bye, goodbye, exit, quit |
| `thanks` | thank you, appreciate it |
| `faq_name` | what is your name, who are you |
| `faq_creator` | who made you, who built you |
| `faq_capabilities` | what can you do, how can you help |
| `faq_weather` | what is the weather, is it raining |
| `faq_time` | what time is it, today's date |
| `fallback` | (anything unrecognized) |

---

## 🛠️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/your-username/simple-ai-chatbot.git
cd simple-ai-chatbot
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv

# Activate on Windows
venv\Scripts\activate

# Activate on macOS/Linux
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the app

```bash
streamlit run app.py
```

The app will open automatically at `http://localhost:8501`

> **Note:** NLTK resources (`punkt`, `wordnet`, `omw-1.4`) are downloaded automatically on first run.

---

## 📦 Dependencies

```
nltk>=3.8
scikit-learn>=1.3
streamlit>=1.28
numpy>=1.24
```

---

## 📊 Performance

| Metric | Value |
|---|---|
| Intent Recognition Accuracy | ~96.7% (30-query manual test) |
| Response Latency | < 10 ms per query |
| Memory Footprint | ~80 MB |
| GPU Required | ❌ No |
| Internet at Runtime | ❌ No |

---

## 🔮 Future Improvements

- [ ] Replace TF-IDF with **sentence-transformers (SBERT)** for semantic understanding
- [ ] Support loading intents from a **JSON/YAML file** dynamically
- [ ] Add **multi-turn context tracking** for follow-up questions
- [ ] Integrate **speech-to-text** (Whisper) for voice input
- [ ] Add an **admin dashboard** to monitor intent hit rates

---

## 👩‍💻 Author

**Vaishnavi Shivaji Mahadik**  
Information Technology, Third Year  
Sanjivani College of Engineering, Kopargaon  
📧 vaishnavim2375@gmail.com

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
