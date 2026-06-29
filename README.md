# Obadh Autosuggest Dataset

Data-only next-word autosuggest corpus and model artifacts for
[`nsssayom/obadh_engine`](https://github.com/nsssayom/obadh_engine).

This repository is intended to be mounted directly at:

```text
data/autosuggest
```

It contains no source code. Corpus building, vocabulary building, training,
export, playground, and runtime code live in `obadh_engine`.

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
  neural/
    autosuggest.onnx
    autosuggest.manifest.json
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

## Model

`models/neural/autosuggest.onnx` is the current browser/runtime snapshot.

| Item | Value |
| --- | --- |
| family | compact fixed-context Transformer |
| task | next Bengali word prediction |
| context | newest `16` committed Bengali tokens |
| vocabulary | `32,768` tokens |
| token coverage | `91.94%` |
| embedding dim | `192` |
| layers / heads | `2` / `4` |
| FFN dim | `512` |
| export | ONNX opset `17` |

Baseline sampled evaluation for this artifact:

| Metric | Value |
| --- | ---: |
| loss | `6.1471` |
| perplexity | `467.38` |
| top-1 | `15.39%` |
| top-3 | `24.79%` |
| top-5 | `29.68%` |

These metrics describe the checked-in v1 runtime artifact. They are useful for
reproducibility and regression checks, but they are not product-quality
autosuggest accuracy.
