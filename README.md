# InsightRover: web research pipeline with embeddings and GPT summaries

Type a research question and InsightRover searches Google, reads the top results, adds the pages most similar to your question (sentence embeddings) to the prompt, and asks GPT-4o-mini for an executive summary: key insights, trends and recommended next steps. Every fetched page and summary is logged to SQLite.

## How it works

```mermaid
flowchart TB
    Q["Research question"] --> GR{"Input check: sanitize + blocklist"}
    GR -- "blocked word" --> STOP["Stops with the reason"]
    SERP["SerpAPI: Google search"]
    OAI["OpenAI API: GPT-4o-mini"]
    subgraph nb ["Runs in a Jupyter notebook"]
        GR -- "ok" --> SR["ResearchAgent: top 5 results"]
        SR --> F["Fetch each page, first 3,000 characters"]
        F --> EMB["SimpleRetriever: all-MiniLM-L6-v2,<br/>3 pages most similar to the query"]
        F --> P["Prompt: 5 results + the 3 similar pages"]
        EMB --> P
        P --> SA["SummaryAgent"]
        F --> DB[("SQLite research_memory.db")]
        SA --> DB
    end
    SR <--> SERP
    SA <--> OAI
    SA --> OUT["Executive summary"]
```

1. **Input check.** The query is stripped of control characters and rejected if it contains a word from a fixed list of violent terms (regex, word boundaries).
2. **Search.** `ResearchAgent` calls SerpAPI's Google engine and keeps the top 5 organic results (title, URL, snippet).
3. **Fetch.** Each result page is downloaded and cut to its first 3,000 characters.
4. **Similarity.** `SimpleRetriever` embeds the fetched pages with `all-MiniLM-L6-v2` and finds the 3 most similar to the query by cosine similarity. Those 3 pages are appended to the findings, so the prompt sees them twice; nothing is dropped or re-ordered.
5. **Summarize.** `SummaryAgent` sends titles, snippets and the first 400 characters of each finding to GPT-4o-mini with a fixed three-part brief (insights, trends, next steps).
6. **Log.** Raw pages and summaries go to `research_memory.db`, and the last 5 entries are printed.

The steps run in a fixed order; "agent" is the name of the classes, not a model choosing tools.

## Tech stack

| Part | Tool |
|---|---|
| Search | SerpAPI (Google engine) |
| Embeddings and similarity | sentence-transformers `all-MiniLM-L6-v2`, scikit-learn cosine similarity, NumPy |
| Summary | OpenAI Python SDK v1, `gpt-4o-mini` |
| Memory | SQLite (Python standard library) |
| Runtime | Jupyter notebook, Python 3 |

## Run it

1. Install the packages:

   ```bash
   pip install openai requests sentence-transformers scikit-learn numpy urllib3 notebook
   ```

   `sqlite3` ships with Python. The `sqlite3-binary` line in `requirements.txt` is not a package on PyPI, so install from the command above rather than `pip install -r requirements.txt`.

2. Set your keys as environment variables, `OPENAI_API_KEY` and `SERPAPI_KEY`. The first notebook cell sets placeholder values; replace them or delete that cell.
3. Open `InsightRover Code.ipynb`, run all cells and type a question at the prompt.

## Results and limits

The notebook keeps one saved run. For the query "Latest Trends in AI" it returns a structured executive summary (key insights, trends, recommended next steps) drawn from the fetched pages, followed by the recent memory rows. There is no quantitative evaluation of summary quality.

### Limits

- Pages are raw HTML cut at 3,000 characters, not cleaned article text, so navigation and markup reach the prompt.
- The similarity step only duplicates the closest pages; a real retrieval step would chunk the text and keep the best passages instead of whole pages.
- The SQLite log is written but not read back into later runs.
- The input check is a keyword blocklist, not a moderation model.
- The SerpAPI request sets `verify=False`; turn certificate checks back on before any real use.

Author: [Sai Suseel Mohan Saride](https://github.com/saisuseelmohan2003) · [Portfolio](https://saisuseelmohan2003.github.io)
