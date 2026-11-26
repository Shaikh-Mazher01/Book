# Book Store Assistant

An end-to-end RAG (Retrieval-Augmented Generation) web application designed to assist bookstore customers by answering queries.

🔗 **Live App:** [View Streamlit Application](https://bookstoreassistant.streamlit.app/)

Ask for books in plain words, in English, Hindi, Urdu or Marathi ("Books by William Shakespeare",
"books between 20 and 100", a language, a store, a price limit). The app searches a catalog of
**17,702 books** collected from eight Indian online bookstores and answers with titles, prices, store
names and links.

---

## What it looks like

### The sidebar, control by control

<img src="docs/screenshots/00-sidebar-annotated.png" alt="Sidebar with numbered controls" width="300">

| # | What you see | What it does |
|---|---|---|
| 1 | **Filters**: "Filter with the price range or stores" |
| 2 | **Store** (drop-down) | Pick one or more of the eight stores to search only those. Empty means all stores.|
| 3 | **Price (Rs)** slider, 20 to 5000 | The cheapest and the most expensive book in the catalog (the cleaning step keeps books priced between Rs 20 and Rs 5,000).|
| 4 | **Rerank results** toggle (off) | When ON, a second, bigger model re-scores the best 30 candidates to put the most relevant on top. It is slower and needs a lot more memory, so keep it **off** on the free Streamlit Cloud. |
| 5 | **Show matching books** toggle (on) | Shows or hides the "Matching books" box under each answer. It only changes what you **see**: the search and the written answer stay exactly the same.|
| 6 | **Clear chat** | Removes the conversation from the screen. Note that every question is searched **on its own**; the app does not remember earlier questions, so a follow-up like "show cheaper ones" will not work. |
| 7 | **17,702 books indexed** | How many **unique** books are searchable. The raw scrape had 19,100 rows; the same book sold in several stores is merged into one. |
| 8 | **Catalog snapshot from 2026-11-18...** | The date the data was collected. Prices and stock may have changed since, so check the store link. |

The buttons in the top right corner (Share, star, pencil, GitHub, the three dots) and **Manage app** at
the bottom are Streamlit Cloud's own controls for the app owner. They are not part of this app.

The text box at the bottom shows an example of how to ask: *Search for book 'Panch Panchayat Aur
Panchayati Raj'*.

---

### Example 1: search by author

**Question typed:** `Books by William Shakespeare`

![Answer to the question "Books by William Shakespeare"](docs/screenshots/01-author-search.png)

- **No "Filters applied" line appears**, because the question has no language, store or price words.
  The search then runs over the whole catalog.
- **Every book is shown in the same format:** title, author, language, price at a store, a one-line
  reason, and a link. Title, author, language, price, store and link come from the **catalog data**
  (the text and details stored for each book); only the **Reason** sentence is written by the AI model
  (Groq). The AI is told never to invent titles, authors, prices or links. For these two books the
  Author field in the catalog is filled in.
- The two books visible here are *Macbeth: Third Series* (Rs 269) and *Twelfth Night* (Rs 86), both
  from 99bookstores. The screenshot is cut off after two; the app retrieves up to five.
- **Why an author search can work:** the author's name is part of the text stored for each book, so the
  keyword half of the search can find it. This only works when the store gave the author somewhere in the
  book's data (see "Known limits" below).

---

### Example 2: a price range

**Question typed:** `books between 20 and 100 price`

![Answer to the question "books between 20 and 100 price"](docs/screenshots/02-price-range-search.png)

- **"Filters applied: Rs 20-100"** shows that the app understood "between 20 and 100" as a price
  filter. This is done by plain code, not by the AI, so the limit is **exact**: both books shown cost
  Rs 99.
- **"Not specified in context"** appears for the author of the first book and for the language of
  the second. That is the honest answer, because the store did not provide those fields; the app
  prefers saying so to guessing. For the first book the AI also mentions two names from the book's topic
  tags as a **hint**; they are not a confirmed author.
- The two books come from two different stores (kitabay and gyaanstore).
- **Tip:** you do not need the word "price". Words left over after the filter is removed (here
  "books price") are still used in the search. `books between 20 and 100` is cleaner. You get the same
  result by moving the **Price** slider in the sidebar.

---

### Example 3: a language

**Question:** the question itself is scrolled out of this screenshot; the answer begins
"Here are some Marathi books available in the catalog".

![Answer listing Marathi books](docs/screenshots/03-marathi-search.png)

- **Every result says "Language: Marathi".** Writing a language name (English, Hindi, Urdu or Marathi)
  in the question turns it into a filter, so only books labelled with that language are returned.
- **Titles and authors appear exactly as the store wrote them**, often in two scripts at once
  (Devanagari and Roman letters, for example `शतपावली | Shatpavali`).
- The four books shown are priced from Rs 60 to Rs 432 and all come from rekhtabooks, each with a
  link to the product page.
- **Where the authors came from:** for these books the catalog's separate Author field is empty. The
  store (rekhtabooks) instead lists the author's name, in both scripts and next to the publisher, in the
  book's **Topics** tags, for example `Arun Phadke, अरुण फडके, Marathi Books, Rajhans Prakashan`.
  The AI read the author from that line. This is usually right, but it is the AI's reading of the tags,
  so confirm it on the product page.
- **A side effect to know about:** about 27% of the books have no language label in the store data.
  When you name a language, those books are left out.

---

## How an answer is produced

```
 your question
      |
      v
 1. Read the filters         language word, "under 300", "between 100 and 500", store name
      |                       (plain code, so the numbers are exact)
      v
 2. Vector search            the question is turned into numbers with a multilingual model;
      |                       the 30 books closest in MEANING are fetched from ChromaDB
      |
 3. Keyword search (BM25)    the 30 books that contain the question's WORDS (names, exact titles)
      |
      v
 4. Merge the two lists      books found by both searches rise to the top (reciprocal rank fusion);
      |                       optional rerank if the toggle is on
      v
 5. Top 5 books              handed to the Groq language model together with strict rules
      |
      v
 6. Answer                   written answer, streamed word by word, plus the "Matching books" box
```

**Why two searches?** Searching by meaning finds "a love story" even when the book says "prem kahani",
but it can miss an exact name. Keyword search is the reverse. Using both covers each other's weak spot.

**Why not just ask the AI?** An AI model alone can invent books and prices. Here the AI only sees the
five books the search found and is told to use nothing else. If nothing fits, it says
"I couldn't find a good match in the catalog" and suggests how to refine the search.

---

## Known limits

- **The Author field is often empty.** About 83% of the books have nothing in it. Author searches
  still work when the name appears somewhere in the book's stored text (for example in the Topics tags,
  as with the Marathi books above), but not when the store gave no author anywhere.
- **Languages are often missing.** About 27% of the books have no language and are skipped when you name
  a language.
- **The catalog is partial.** The largest stores were capped at 2,000 products per collection while
  scraping.
- **Exam-preparation guides are included** (mostly from one publisher), next to regular books.
- **No live data:** snapshot date 2026-11-18, no ratings, no stock check.
- **No memory:** each question is answered on its own.

---

## Run it yourself

Needs Python 3.10 or newer.

```bash
python -m venv .venv
.venv\Scripts\activate            # Mac/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env              # Windows: copy .env.example .env
streamlit run app.py
```

Open `.env` and **replace the whole placeholder** with your Groq key, for example
`GROQ_API_KEY=gsk_...`. The app treats any non-empty value as a key, so a leftover placeholder will
produce an "LLM error" instead of an answer. If no key is set at all, the app still works: it shows the
matching books and no written answer.

**The first start is slow.** The app downloads the embedding model (about 470 MB) and, if the
`books_db/` folder does not exist yet, builds the search index from `data/processed/books_docs.jsonl`.
This takes a few minutes on a CPU and happens once.

### Rebuilding the data (optional)

The cleaned catalog is already in the repo, so you can skip this. To start from scratch:

```bash
python scripts/scrap.py              # scrape the stores        -> data/raw/raw_data.csv
python scripts/data_clean.py         # clean, merge duplicates  -> data/processed/books_docs.jsonl
python scripts/build_index.py --reset    # embed the books      -> books_db/
```

`data_clean.py` drops non-book items and prices outside Rs 20-5,000, and merges the same book listed by
several stores into one entry (keeping the cheapest price and listing the others).

## Project layout

```
app.py                 the Streamlit app
kitab/
  config.py            model names and settings
  query.py             reads language / price / store out of a question
  retriever.py         builds the index, runs vector + keyword search, merges results
scripts/
  scrap.py             scrapes the stores
  data_clean.py        cleans and merges the data
  build_index.py       embeds the books into ChromaDB
data/
  raw/raw_data.csv                 what the scraper collected
  processed/books_docs.jsonl       one cleaned document per book (used by the app)
  processed/clean_data.csv         the same data as a readable table
requirements.txt       Python packages
.env.example           template for your API key
```

## Settings

| Variable | Purpose | Default |
|---|---|---|
| `GROQ_API_KEY` | turns on written answers | not set (books shown, no written answer) |
| `GROQ_MODEL` | which Groq model writes the answers | `qwen/qwen3.8-27b` |
| `BOOKS_DB_DIR` | where the ChromaDB index is stored | `./books_db` |

## Deploying on Streamlit Community Cloud

1. Push the repo to GitHub and create the app from `app.py`.
2. In the app's **Settings -> Secrets** add your key (the `.env` file is never uploaded to GitHub):
   ```toml
   GROQ_API_KEY = "your_key_here"
   ```
3. On the first start (and after a restart) the app builds the index, which takes a few minutes and uses a
   lot of CPU. The free tier may **throttle** the app for a while. It keeps running, only slower, and the
   throttle ends by itself. Avoid repeated reboots, and keep **Rerank** off.
