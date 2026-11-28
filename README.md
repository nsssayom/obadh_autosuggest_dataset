# Obadh Autosuggest Dataset

Data-only next-word autosuggest corpus and model artifacts for
[`nsssayom/obadh_engine`](https://github.com/nsssayom/obadh_engine).

This repository is intended to be mounted directly at:

```text
data/autosuggest
```

It contains no source code. Corpus extraction, vocabulary building, model
artifact generation, playground code, and runtime code live in `obadh_engine`.

## Contents

```text
corpus/
  manifest.json
  documents.tsv.gz
  benchmark-exclusions.txt
  sentences/
    banglatlit.tsv.gz
    epub.tsv.gz
    news.tsv.gz
    tatoeba.tsv.gz
    wiki.tsv.gz
    youtube.tsv.gz
models/
  ngram/
    autosuggest-ngram.bin
    autosuggest-ngram.manifest.json
    autosuggest-ngram-c64.bin
    autosuggest-ngram-c64.manifest.json
    autosuggest-ngram-c64.vocab.tsv
    vocab.tsv
    vocab.manifest.json
  neural/
    autosuggest-generator-gru256-topk128-c64-balanced.manifest.json
    autosuggest-generator-gru256-topk128-c64-balanced.onnx
    autosuggest-generator-gru256-topk128-c64-balanced.int8.onnx
    autosuggest-generator-gru256-topk128-c64-balanced.mlpackage/
```

Large corpus/model files are stored with Git LFS. After cloning the main repo,
run its root `./init.sh`; it initializes this submodule and resolves LFS files.

Manual recovery command:

```bash
git submodule update --init --recursive -- data/autosuggest
git -C data/autosuggest lfs pull
```

## Corpus

The corpus is sentence-order Bengali text, not a word-frequency lexicon.

| Source | Documents | Sentences | Tokens |
| --- | ---: | ---: | ---: |
| curated EPUB | `13` | `159,068` | `1,472,288` |
| Bangla Wikipedia | `169,736` | `4,297,804` | `54,560,642` |
| Bangla newspaper | `408,471` | `8,887,488` | `105,605,338` |
| total | `578,220` | `13,344,360` | `161,638,268` |

Admission keeps Bangla token sequences, rejects Assamese-only letters and
malformed shaping artifacts, normalizes to NFC, and drops very short fragments.

Colloquial sources, imported with `tools/autosuggest/import_colloquial.py`
using the same tokenization (one document per comment or sentence):

| Source | Sentences | Tokens | License | Origin |
| --- | ---: | ---: | --- | --- |
| `banglatlit` | `56,717` | `425,532` | MIT, Copyright (c) 2024 Aplycaebous | [BanglaTLit](https://github.com/farhanishmam/BanglaTLit) `BanglaTLit_train.csv` (train split only), `text_bengali` |
| `tatoeba` | `15,711` | `103,925` | CC BY 2.0 FR, Tatoeba contributors | [Tatoeba](https://tatoeba.org/en/downloads) Bengali export, 2026-11-21 |
| `youtube` | `16,069` | `133,890` | CC BY 4.0, Salim Sazzed | [Bengali YouTube drama comments](https://data.mendeley.com/datasets/p6zc7krs37/4) (W-NUT 2020), v4 |

BanglaTLit and the YouTube set are user comments scraped by their compilers;
the licenses above are the compilers' grants. Only n-gram statistics derived
from them ship in the runtime artifact.

`corpus/benchmark-exclusions.txt` holds 64-bit hashes of every 5-gram (with a
leading `<bos>`) of the romanization benchmark's dev and test sentences
(Dakshina, BanglaTLit validation and test), written by
`tools/autosuggest/build_benchmark_exclusions.py`. The n-gram builder drops any
corpus sentence that shares one, so benchmark scores are not inflated by
memorized sentences. It stores no benchmark text.

## Runtime Artifacts

`models/ngram/autosuggest-ngram.bin` is the browser snapshot: a V3
count-ordered artifact (raw count with suffix backoff) over the 32,768-token
`vocab.tsv`. `autosuggest-ngram-c64.bin` is the native artifact. Since engine
V4 support it is an interpolated artifact built by
`tools/autosuggest/build_interpolated_ngram.py`: candidates carry a quantized
modified Kneser-Ney cost and each context row the cost of backing off from it,
so the runtime ranks all orders on one probability scale. Its vocabulary is
`vocab.tsv` plus 4,028 colloquial words appended at IDs `32768..`, written to
`autosuggest-ngram-c64.vocab.tsv`; existing IDs are unchanged. The header
lists that base vocab as a legacy prefix, so personal snapshots saved against
the V3 artifact import unchanged and are re-stamped with the V4 fingerprint.

| Item | c16 (V3, browser) | c64 (V4, native) |
| --- | --- | --- |
| context | newest `3` committed tokens | newest `3`, `<bos>`-anchored at sentence start |
| vocabulary | `32,768` | `36,796` |
| unigram fallback | `4,096` | `4,096` |
| bigram / trigram / fourgram rows | `32,533` / `433,470` / `152,587` | `36,505` / `583,487` / `158,112` |
| candidate rows | `1,679,620` | `2,268,546` |
| max candidates per context | `16` | `32` |
| candidate record | `8` bytes, u32 token + u32 count | `8` bytes, u16 token + u16 cost + u32 count |
| score | raw count, longest row first | interpolated modified Kneser-Ney, per-document capped counts |
| artifact bytes | `25,195,978` | `32,621,496` |
| artifact fingerprint | | `952995078c1319ca` |
| accepted legacy snapshot vocab | | first `32,768` tokens, fingerprint `2607434018` (V3 vocab) |

The c64 build drops corpus sentences sharing a 5-gram with the romanization
benchmark (`65,793` sentences), weights the colloquial sources 10x, counts an
n-gram at most twice per 100-sentence document window, and never stores a word
from the engine's suggestion safety list. Romanization benchmark next-word
accuracy (test split, top-1/top-3/top-6):

| Artifact | Dakshina sentences | BanglaTLit comments |
| --- | --- | --- |
| previous c64 (V3, trained on 7,332 benchmark sentences) | 11.58 / 19.23 / 24.58 | 3.57 / 6.68 / 10.06 |
| previous recipe, benchmark sentences removed | 10.76 / 18.30 / 23.69 | 3.57 / 6.66 / 10.06 |
| current c64 (V4) | 10.93 / 18.52 / 23.80 | 9.05 / 16.24 / 21.57 |

Historical notes for the V3 profiles follow. Replay evaluation for the c16 mobile profile:

| Metric | Value |
| --- | ---: |
| top-1 | `11.98%` |
| top-3 | `20.08%` |
| top-5 | `24.03%` |
| top-10 | `29.67%` |

Replay metrics are measured on corpus rows also used for counting. Treat them
as profile-comparison and regression signals, not held-out product accuracy.

Held-out profile probe, trained on the first `100,000` sentences per source and
evaluated on the next `25,000` sentences per source:

| Profile | Held-out top-1 | Held-out top-5 | Held-out top-10 |
| --- | ---: | ---: | ---: |
| trigram c5 min8 count/backoff | `8.12%` | `16.64%` | `18.22%` |
| trigram c5 min8 Kneser-Ney | `8.12%` | `16.80%` | `18.38%` |
| fourgram c5 min4 count/backoff | `8.97%` | `18.28%` | `19.91%` |
| fourgram c5 min4 scored backoff | `8.97%` | `18.28%` | `19.91%` |
| fourgram c5 min4 Kneser-Ney | `8.95%` | `18.39%` | `20.20%` |
| fourgram c16 min4 count/backoff | `8.97%` | `18.28%` | `22.87%` |
| fourgram c16 min4 Kneser-Ney | `8.95%` | `18.39%` | `22.96%` |
| fourgram c16 min4, EPUB weight 2 | `8.75%` | `18.21%` | `22.72%` |

The checked-in c16 artifact uses compact fourgram backoff rows with
bigram/trigram `min-count=8`, fourgram `min-count=14`, and `backoff-alpha=0.4`.
That keeps lookup comfortably below a microsecond while giving a larger hidden
candidate pool than the five visible UI slots.

Note: the neural package below was trained and validated against the previous
V3 c64 artifact (fingerprint `b311c36a29c4579b`, vocab `2607434018`). Its
manifest still pins that artifact, so `validate-generator` rejects the V4 c64
until the package is retrained or re-validated on it. No shipping client uses
the neural path today.

`models/neural/autosuggest-generator-gru256-topk128-c64-balanced.*` is the
current neural autosuggest package. It does not replace retrieval: the c64
n-gram artifact still supplies the bounded static pool, while the GRU emits a
top-128 vocabulary proposal set and scores the static c64 pool from the same
fixed `16`-token context. A scored-union policy keeps the first static slot
locked, then merges neural and static candidates for the remaining visible
slots.

| Item | Value |
| --- | --- |
| architecture | GRU full-vocabulary generator + c64 scorer head |
| parameters | `8,820,224` |
| Obadh token ID buffer | `uint32` |
| ONNX context/candidate tensors | `[1, 16]` / `[1, 64]` int64 IDs |
| Core ML context/candidate tensors | `[1, 16]` / `[1, 64]` int32 IDs |
| output tensors | `[1, 128]` token IDs, `[1, 128]` scores, `[1, 64]` static scores |
| fp32 ONNX | `68,822,397` bytes |
| INT8 ONNX | `18,492,708` bytes |
| Core ML mlpackage | `17,668,804` bytes |
| Core ML target | iOS 17, float16, compute unit `cpu_and_ne` |
| Rust scored-union handoff | `~14.38 us` release, personal-aware |
| active runtime heap | `37,624` bytes for generator + one personal session |
| configured runtime heap limit | `192,824` bytes for generator + one personal session |
| local INT8 ONNX graph | `~434 us` per item |
| local Core ML graph | `~459 us` per item |

Held-out c64 generator gate:

| Path | top-1 all | top-5 all | top-10 all |
| --- | ---: | ---: | ---: |
| static c64 pool | `16.84%` | `31.34%` | `37.99%` |
| scored-union GRU256 | `16.84%` | `32.89%` | `39.42%` |

The selected scored-union profile improves top-5 and MRR on the held-out EPUB,
news, and Wikipedia slices. The package manifest records hashes, byte sizes,
tensor shapes, dtype contracts, source-balanced quality metrics, and local
runtime measurements. Use it as the compatibility contract for native
integrations.

Validate the packaged generator against the c64 retriever from the main repo:

```bash
cargo run --release --bin obadh-autosuggest -- validate-generator \
  --model data/autosuggest/models/ngram/autosuggest-ngram-c64.bin \
  --manifest data/autosuggest/models/neural/autosuggest-generator-gru256-topk128-c64-balanced.manifest.json \
  --pretty
```

The command checks the n-gram fingerprint/vocabulary contract and verifies that
the referenced ONNX/Core ML package files are present with the recorded byte
sizes. Use `--asset-root` if these paths are staged under a different bundle
root.

Runtime benchmark note:

| Mode | Mean lookup |
| --- | ---: |
| committed `AutosuggestContext` | `0.138 us` |
| session with personal overlay | `0.196 us` |
| parse text on each call | `0.385 us` |

Keyboard integrations should use the context path and keep the candidate output
buffer caller-owned and reusable.
