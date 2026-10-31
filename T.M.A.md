# TMA — tiny memory assistant

TMA is a small, CPU-only learning engine. It reads Wikipedia, stores what it read in
compact `.bin` shards, and answers questions from those shards with citations. It also
keeps a word-trigram model that can "dream" — finish a sentence in the style of what it
read.

It is **not an LLM**, and it does not pretend to be one. There is no GPU, no API key,
no download of pretrained weights, and no cloud service. What it knows is exactly what
it has read, and it shows you the sources.

```
Wikipedia API  ->  clean text  ->  shard.tma.bin  ->  BM25 index  ->  answer + sources
                                              \->  word-trigram model  ->  /dream
```

## Quick start

Requires Node.js 20 or newer. No dependencies, no install step.

```bash
./learn                                   # interactive terminal
./learn photosynthesis "black holes"      # read those topics into memory
./learn --random 3                        # read three random articles
./learn ask "why is the sky blue"         # answer with citations
./learn ask "who was Ada Lovelace" --voice   # dream instead of recall
./learn serve                             # open the web lab at 127.0.0.1:8787
```

Inside the interactive terminal:

```
/learn                     learn one random article
/learn coffee              learn a topic
/random 5                  learn five random articles
/ask why is the sky blue   answer from memory
/dream the ocean           finish a thought with the word model
/stats  /list  /train  /serve  /export  /quit
```

Anything you type that does not start with `/` is treated as a question.

Typing `./learn` in a terminal starts this prompt. Piping input also works:

```bash
printf '/learn coffee\n/quit\n' | ./learn
```

## The web lab

`./learn serve` starts a local server on `127.0.0.1:8787` and opens the lab:

```bash
./learn serve --port 9000 --no-open
```

From the lab you can:

- **Ask** in Recall mode (sources, confidence, supporting sentences) or Dream mode.
- **Teach** it a topic — the browser queues real Wikipedia articles through `/api/learn`,
  writes a new shard, and retrains the word model, streaming progress into the console.
- Browse **Memory**, every article it has read, with per-article Ask buttons.

The page is also a static demo: open `web/index.html` directly and it answers recall
questions from the bundled 5-article corpus (`web/demo-data.js`). Dream and learning
need the local server.

## The memory format

Each learning session writes one file, `data/shards/<timestamp>-<slug>.tma.bin`. It is a
self-describing container:

| Part | Bytes | Contents |
|---|---|---|
| magic | 8 | `TMASHARD` |
| version | 4 | uint32BE, currently `1` |
| header length | 4 | uint32BE |
| header | n | JSON: format, generator, createdAt, source, license, licenseUrl, count, topics, SHA-256, rawBytes |
| raw length | 4 | uint32BE |
| body length | 4 | uint32BE |
| body | m | deflateRaw(JSON articles) |

The word model uses the same container with magic `TMAMODEL`. Every read verifies the
magic, version, lengths, and the SHA-256 of the uncompressed body, so a truncated or
edited shard is rejected instead of silently corrupting an answer. Writes go to a
temporary file and are renamed into place, so an interrupted write cannot leave a
half-valid shard.

Articles are stored as cleaned plain text (references, "See also", headings and
citation markers stripped) with title, description, canonical URL, thumbnail, fetch
time, and license metadata. The demo corpus is committed; personal learning data under
`data/shards/*.bin` and `data/model.bin` is ignored by git.

## How answers are made

- **Recall** (`ask`, default): BM25 (k1 = 1.4, b = 0.72) over an inverted index with a
  title boost, then sentence scoring inside the best-matching article. The answer is
  composed from the highest-scoring sentences; extra points are only shown when they
  match at least two query roots and score close to the lead. Every answer cites the
  Wikipedia article(s) it came from and reports a confidence score.
- **Dream** (`--voice`, `/dream`): a pruned bigram/trigram word model trained on the
  same corpus. It produces fluent-ish adjacent prose, not facts; the CLI and lab both
  label it as such.

TMA refuses rather than fabricates: if nothing in memory matches, it says so.

## Commands

| Command | What it does |
|---|---|
| `./learn` | interactive terminal |
| `./learn <topic...>` | fetch and store Wikipedia articles |
| `./learn --random N` | fetch N random articles |
| `./learn --demo <topic>` | write into the committed demo corpus (`data/demo/`) |
| `./learn ask "..."` | answer from memory (`--json`, `--voice` available) |
| `./learn dream "..."` | generate text with the word model |
| `./learn serve` | local web lab (`--port`, `--no-open`) |
| `./learn stats` | memory, shards and model summary |
| `./learn list` | list every stored article |
| `./learn train` | rebuild the word model from memory |
| `./learn export` | refresh `web/demo-data.js` from the demo corpus |
| `./learn help` | usage |

`npm test` runs the unit and HTTP server tests (`node --test tests/`).

## Layout

```
bin/tma.js         executable entry point
learn              ./learn — same entry, no npm needed
src/config.js      paths, version, Wikipedia endpoint, license
src/util.js        hashing, slugs, formatting, atomic writes
src/text.js        normalization, tokenizing, stemming, sentence splitting, cleaning
src/wiki.js        MediaWiki API client (search, article fetch, random, rate limit backoff)
src/shard.js       binary container encode/decode with SHA-256 verification
src/index.js       BM25 index, sentence scoring, answer composition
src/markov.js      word-trigram model training and sampling
src/corpus.js      loading, learning, stats, demo export, model rebuild
src/server.js      local HTTP API + static file server
src/cli.js         commands and the /learn REPL
web/               the memory lab (index.html, styles.css, app.js, demo-data.js)
data/demo/         committed 5-article demo shard and model
data/shards/       your learned shards (git-ignored)
tests/             node --test suites
```

## Honest limits

- It answers by retrieving text it has read. It cannot reason, calculate reliably, or
  combine facts the way an LLM can.
- Its knowledge is bounded by the articles it has fetched; ask about anything else and
  it will tell you it does not know.
- Dream output is a word-level Markov chain. It can be grammatical for a clause and
  nonsensical across a paragraph. It is labelled, never presented as an answer.
- One article is capped at 14,000 characters of extract; Wikipedia tables, images and
  long reference lists are intentionally dropped.

## Data and license

Article text and extracts come from English Wikipedia via the MediaWiki API and are
used under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Each shard
records the license and source, and answers cite the article URL. The bundled demo
corpus (`data/demo/`, `web/demo-data.js`) is derived from Wikipedia under the same
license.

The TMA source code in this repository is yours to use and modify.

