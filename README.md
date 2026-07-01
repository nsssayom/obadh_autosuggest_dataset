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
  sentences/
    epub.tsv.gz
    news.tsv.gz
    wiki.tsv.gz
models/
  ngram/
    autosuggest-ngram.bin
    autosuggest-ngram.manifest.json
    autosuggest-ngram-c64.bin
    autosuggest-ngram-c64.manifest.json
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

## Runtime Artifacts

`models/ngram/autosuggest-ngram.bin` is the current browser/runtime snapshot.
It is a fixed-width binary next-word candidate generator designed for mmap on
native targets and byte-buffer loading in WASM. `autosuggest-ngram-c64.bin`
uses the same vocabulary and context rows with a wider hidden candidate pool for
neural reranking.

| Item | Value |
| --- | --- |
| family | bounded n-gram LM |
| task | next Bengali word prediction |
| context | newest `3` committed Bengali tokens |
| vocabulary | `32,768` tokens |
| token coverage | `91.94%` |
| unigram fallback | top `4,096` tokens |
| bigram rows | `32,533` |
| trigram rows | `433,470` |
| fourgram rows | `152,587` |
| c16 candidate rows | `1,679,620` |
| c16 max candidates per context | `16` |
| c16 candidate record | `8` bytes, token + count |
| c16 artifact bytes | `25,195,978` |
| c64 candidate rows | `2,215,907` |
| c64 max candidates per context | `64` |
| c64 candidate record | `8` bytes, token + count |
| c64 artifact bytes | `29,486,274` |
| score | raw count with suffix backoff |
| native c16 context lookup | `~0.185 us` |

Replay evaluation for the current c16 mobile profile:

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
