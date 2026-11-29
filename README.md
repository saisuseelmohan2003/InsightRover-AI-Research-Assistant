# InsightRover: web research agent with retrieval and summaries

Type a research question and InsightRover searches Google, reads the top results, picks the passages closest to your question with sentence embeddings, and asks GPT-4o-mini for an executive summary: key insights, trends and recommended next steps. Every fetched page and summary is logged to SQLite.

## How it works

```mermaid
flowchart LR
    Q["Research question"] --> GR{"Input check<br/>sanitize + blocklist"}
    GR -- "blocked word" --> STOP["Stops with the reason"]
    GR -- "ok" --> SR["ResearchAgent<br/>SerpAPI Google search, top 5"]
    SR --> F["Fetch each result page<br/>first 3,000 characters"]
    F --> EMB["SimpleRetriever<br/>all-MiniLM-L6-v2 embeddings<br/>top 3 by cosine similarity"]
    F --> P["Prompt: titles, snippets,<br/>page excerpts + top 3 passages"]
    EMB --> P
    P --> LLM["SummaryAgent<br/>OpenAI GPT-4o-mini"]
    LLM --> OUT["Executive summary"]
    F --> DB[("SQLite<br/>research_memory.db")]
    LLM --> DB

    subgraph nb ["Runs in a Jupyter notebook on your machine"]
        GR
        F
        EMB
        P
        DB
    end
```

1. **Input check.** The query is stripped of control characters and rejected if it contains a word from a fixed list of violent terms (regex, word boundaries).
2. **Search.** `ResearchAgent` calls SerpAPI's Google engine and keeps the top 5 organic results (title, URL, snippet).
3. **Fetch.** Each result page is downloaded and cut to its first 3,000 characters.
4. **Retrieve.** `SimpleRetriever` embeds the fetched pages with `all-MiniLM-L6-v2` and returns the 3 closest to the query by cosine similarity.
5. **Summarize.** `SummaryAgent` sends the titles, snippets, page excerpts and the 3 retrieved passages to GPT-4o-mini with a fixed three-part brief (insights, trends, next steps).
6. **Log.** Raw pages and summaries go to `research_memory.db`, and the last 5 entries are printed.

## Tech stack

| Part | Tool |
|---|---|
| Search | SerpAPI (Google engine) |
| Embeddings and ranking | sentence-transformers `all-MiniLM-L6-v2`, scikit-learn cosine similarity, NumPy |
| Summary | OpenAI Python SDK v1, `gpt-4o-mini` |
| Memory | SQLite (Python standard library) |
| Runtime | Jupyter notebook, Python |

## Run it

1. Install the packages:

   ```bash
   pip install openai requests sentence-transformers scikit-learn numpy urllib3 notebook
   ```

   `sqlite3` ships with Python. The `sqlite3-binary` line in `requirements.txt` is not a package on PyPI, so install from the command above rather than `pip install -r requirements.txt`.

2. Set your keys as environment variables, `OPENAI_API_KEY` and `SERPAPI_KEY`. The first notebook cell sets placeholder values; replace them or delete that cell.
3. Open `InsightRover Code.ipynb`, run all cells and type a question at the prompt.

## Results

The notebook keeps one saved run. For the query "Latest Trends in AI" it returns a structured executive summary (key insights, trends, recommended next steps) drawn from the fetched pages, followed by the recent memory rows. There is no quantitative evaluation of summary quality.

## Limits

- Pages are raw HTML cut at 3,000 characters, not cleaned article text, so navigation and markup reach the prompt.
- Retrieval ranks the pages fetched in the same run; the SQLite log is written but not read back into retrieval.
- The input check is a keyword blocklist, not a moderation model.
- The SerpAPI request sets `verify=False`; turn certificate checks back on before any real use.

Author: [Sai Suseel Mohan Saride](https://github.com/saisuseelmohan2003) · [Portfolio](https://saisuseelmohan2003.github.io)
