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
    vocab.tsv
    vocab.manifest.json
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

## Runtime Artifact

`models/ngram/autosuggest-ngram.bin` is the current browser/runtime snapshot.
It is a fixed-width binary next-word candidate generator designed for mmap on
native targets and byte-buffer loading in WASM.

| Item | Value |
| --- | --- |
| family | bounded n-gram LM |
| task | next Bengali word prediction |
| context | newest `2` committed Bengali tokens |
| vocabulary | `32,768` tokens |
| token coverage | `91.94%` |
| unigram fallback | top `4,096` tokens |
| bigram rows | `32,266` |
| trigram rows | `338,823` |
| candidate rows | `732,738` |
| artifact bytes | `15,998,954` |
| native mean lookup | `~0.27 us` |

Replay evaluation for this mobile profile:

| Metric | Value |
| --- | ---: |
| top-1 | `12.04%` |
| top-3 | `20.48%` |
| top-5 | `23.65%` |
| top-10 | `25.42%` |

Replay metrics are measured on corpus rows also used for counting. Treat them
as profile-comparison and regression signals, not held-out product accuracy.
