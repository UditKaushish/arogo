# Arogo

Question answering over medical textbooks (anatomy, pharmacology and pathology), built as an AI internship assignment for Arogo.

A question goes through a hybrid retrieval pipeline and the best passages are passed to a language model to produce the answer.

## How it works

1. **Query expansion** using WordNet synonyms (NLTK)
2. **Lexical search** with BM25 (`rank_bm25`)
3. **Semantic search** with `all-MiniLM-L6-v2` sentence embeddings
4. **Re-ranking** of the combined results with the `cross-encoder/ms-marco-MiniLM-L-6-v2` cross-encoder
5. **Answer generation** from the top passages with GPT-2

The textbook content is indexed as a hierarchy of chapters and sections in `api/hierarchical_structure.json`.

## Structure

| Path | Contents |
|---|---|
| `api/api_ar.py` | Flask API exposing `POST /query` |
| `api/hierarchical_structure.json` | Hierarchical text index used for retrieval |
| `my-app/` | Next.js frontend that sends questions to the API |
| `Arogo_AI_Internship.ipynb` | Notebook used to parse the textbooks and build the pipeline |

## Run locally

Tested with Python 3.9 and Node.js 22.

API (first terminal):

```bash
cd api
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirement.txt
python api_ar.py
```

The first start downloads the three models (about 700 MB in total) and the NLTK data, then embeds the textbook passages. The API is ready when it prints `Running on http://127.0.0.1:5000`; with the models already downloaded that takes one to two minutes. It needs roughly 2 GB of free memory. Check it with:

```bash
curl -X POST http://127.0.0.1:5000/query -H "Content-Type: application/json" -d '{"query": "What are the side effects of aspirin?"}'
```

Use `127.0.0.1` rather than `localhost` here: on macOS, `localhost:5000` can be answered by the AirPlay Receiver instead of the API.

Frontend (second terminal):

```bash
cd my-app
npm install
npm run dev
```

The app runs at http://localhost:3000 and sends each question to the API at http://127.0.0.1:5000/query. For a production build, run `npm run build` and then `npm start`.

## Notes

The source textbook PDFs are not included in this repository. To rebuild the index, place your own copies in `data/` and run the notebook.
