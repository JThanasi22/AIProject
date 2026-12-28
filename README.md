Albanian version: [README.sq.md](README.sq.md)

# Albanian Criminal Code AI Assistant

A Flask web app that answers Albanian-language questions about the Criminal Code of Albania by retrieving the most similar indexed articles with sentence embeddings and FAISS.

The repository includes the parsed article file, embeddings, and FAISS index, so the app can start after dependency installation. Rebuild those files with the scripts below when the source text changes.

## How the pipeline works

1. **Source text.** `download_code.py` loads the Criminal Code in this order:
   - a local PDF named `Ligj nr. 7895-1995- Kodi penal -i përditësuar.pdf` (project root or `data/`), extracted with `pdfplumber` or `PyPDF2`
   - HTTP pages on `https://pp.gov.al`, parsed with BeautifulSoup
   - existing `data/criminal_code_raw.txt`
2. **Article parsing.** A regular expression splits the text on headings that match `Neni` or `Artikulli` plus an integer. Each kept record is stored in `data/articles.json` with `number`, `text`, and `full_text`.
3. **Embeddings.** `create_index.py` encodes each article `full_text` with `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`. The committed index has 269 vectors of dimension 384.
4. **FAISS index.** Vectors are L2-normalized and stored in `faiss.IndexFlatIP`, which ranks by inner product (cosine similarity on the normalized vectors). Search is exact over the full index.
5. **Answer generation.** `CriminalCodeAssistant.find_relevant_articles` embeds the question, searches the top 3 articles, and `_build_simple_answer` returns those article texts in a fixed Albanian template. The Flask route `/api/ask` calls `generate_answer(..., use_llm=False)`, so the web app uses this retrieval path.
6. **Web UI.** `templates/index.html` and `static/js/chat.js` send the question to `POST /api/ask` and render the answer plus the retrieved articles.

```mermaid
flowchart TD
    pdf[Local Criminal Code PDF]
    web[pp.gov.al HTML]
    raw[data/criminal_code_raw.txt]
    parse[download_code.py parse articles]
    articles[data/articles.json]
    embed[create_index.py MiniLM embeddings]
    npy[data/embeddings.npy]
    faiss[data/faiss_index.index IndexFlatIP]
    ui[Browser chat UI]
    flask[Flask app.py]
    search[CriminalCodeAssistant top-3 search]
    answer[Albanian template answer plus articles]

    pdf --> parse
    web --> parse
    raw --> parse
    parse --> raw
    parse --> articles
    articles --> embed
    embed --> npy
    embed --> faiss
    ui -->|POST /api/ask| flask
    flask --> search
    faiss --> search
    articles --> search
    search --> answer
    answer --> ui
```

`chatbot.py` also contains an optional OpenAI path (`gpt-3.5-turbo`) that runs only when `generate_answer` is called with `use_llm=True` and `OPENAI_API_KEY` is set. The web route does not enable that path.

## Tech stack

| Layer | What the code uses |
| --- | --- |
| Language | Python 3.12 (`runtime.txt`) |
| Web | Flask, HTML, CSS, vanilla JavaScript |
| Retrieval | `sentence-transformers`, FAISS (`faiss-cpu`), NumPy |
| Ingestion | `requests`, BeautifulSoup4, `pdfplumber`, `PyPDF2` |
| Config | `python-dotenv`, `config.py` |
| Declared extras | `requirements.txt` also lists `openai`, `gunicorn`, `pandas`, `lxml`, `tqdm`, and CPU `torch` |

The embedding model, data paths, host `0.0.0.0`, and port `8080` are set in `config.py`.

## Setup and usage

```bash
git clone https://github.com/JThanasi22/AIProject.git
cd AIProject
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python app.py
```

Open [http://localhost:8080](http://localhost:8080).

`setup.sh` creates the virtualenv, installs `requirements.txt`, and creates the `data`, `templates`, and `static` directories:

```bash
bash setup.sh
source venv/bin/activate
python app.py
```

The first assistant load downloads `paraphrase-multilingual-MiniLM-L12-v2` from Hugging Face.

### Rebuild the index

The PDF and `data/criminal_code_raw.txt` are already in the repository. To parse articles and rebuild the FAISS files:

```bash
python download_code.py
python create_index.py
```

If the PDF is missing, place the Criminal Code PDF in the project root, or put the plain text in `data/criminal_code_raw.txt`, then run the same two commands.

### HTTP API

```bash
curl -X POST http://localhost:8080/api/ask \
  -H "Content-Type: application/json" \
  -d '{"question":"Si dënohet vjedhja?"}'
```

`GET /health` reports whether the assistant loaded.

### Python API

```python
from chatbot import CriminalCodeAssistant

assistant = CriminalCodeAssistant()
result = assistant.generate_answer("Si dënohet vjedhja?")
print(result["answer"])
for article in result["articles"]:
    print(article["article_number"], article["full_text"])
```

## Environment variables

| Name | Role |
| --- | --- |
| `OPENAI_API_KEY` | Optional. Read from the environment or a local `.env` file. Used only when `generate_answer` is called with `use_llm=True`. |

Host and port come from `config.py` (`HOST`, `PORT`), not from environment variables.

## Project structure

```
.
├── app.py                      # Flask routes: /, /api/ask, /health
├── chatbot.py                  # Embedding search and answer assembly
├── config.py                   # Model name, data paths, host, port
├── download_code.py            # PDF/HTML/text ingestion and article parsing
├── create_index.py             # Embeddings and FAISS index
├── setup.sh                    # Virtualenv and dependency install
├── requirements.txt
├── runtime.txt                 # python-3.12
├── README.md
├── README.sq.md
├── Ligj nr. 7895-1995- Kodi penal -i përditësuar.pdf
├── data/
│   ├── README.md
│   ├── criminal_code_raw.txt
│   ├── articles.json
│   ├── embeddings.npy
│   ├── embeddings_metadata.json
│   └── faiss_index.index
├── templates/
│   └── index.html
└── static/
    ├── css/style.css
    ├── js/chat.js
    └── images/
```

## Example questions

The UI is written for Albanian questions. These are the examples from the original project notes and the chat welcome text:

| Albanian | English |
| --- | --- |
| Çfarë është vrasja dhe si dënohet? | What is murder, and how is it punished? |
| Si dënohet vjedhja? | How is theft punished? |
| Çfarë është shpërblimi dhe si funksionon? | What is a reward, and how does it work? |

The app returns the three indexed articles with the highest similarity scores and quotes their stored text.

## Limitations

- This project is an educational retrieval demo. It does **not** provide legal advice. Confirm any legal question against the official Criminal Code and a qualified lawyer.
- The current parser keeps the article heading line. In the committed `data/articles.json`, records are mainly titles. Full paragraphs remain in `data/criminal_code_raw.txt` and the PDF.
- Headings whose captured text is 20 characters or shorter are dropped. Integer articles such as 78 (`Vrasja me paramendim`) and 134 (`Vjedhja`) are present in the raw text and absent from the index.
- Headings such as `Neni 1/a` are parsed as the integer prefix (`1`) and are not stored as separate article IDs.
- The committed index contains 269 articles. Retrieval quality follows those stored titles and the multilingual MiniLM model.
- The web UI always uses the template answer built from retrieved articles.
- `python app.py` starts the Flask development server with `debug=True`.

## Data source

Criminal Code of the Republic of Albania, Law No. 7895, dated 27.1.1995, as updated in the committed PDF and `data/criminal_code_raw.txt`. The UI footer cites `pp.gov.al`.
