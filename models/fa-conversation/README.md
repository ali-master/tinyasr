# Conversational Persian

This optional checkpoint targets informal Persian speech. It reduced errors on a small telephone benchmark but increased errors on FLEURS, particularly on sentences containing digits. Keep the standard Persian model for general use.

## Build from a source checkout

Run from the repository root with Python 3. No downloads or extra Python packages are needed.

```sh
python3 models/fa-conversation/build.py fa-conversation.tzf
```

Pass the uncompressed file to `tinyasr_load_file` with the usual decompressed Silero VAD. Use language `fa` and leave context unset. The script refuses to overwrite an existing file. It checks both the base and the reconstructed model against their SHA-256 digests.

## Weights

The base is [fa.tzf.gz at c2e03f2](https://github.com/dkaraush/tinyasr/blob/c2e03f26442ab2e4b9e14c3919a85eede2f86d84/models/fa.tzf.gz). The [Apache 2.0 license](../../LICENSE) covers this modified projection. The 266 KiB file contains only the two replacement payloads for `joiner.encoder_proj`, in order.

- The 512 × 512 INT8 matrix is followed by 4,096 little-endian FP16 scales, one per 64 weights.
- The bias contains 512 little-endian FP32 values.

All other bytes stay unchanged. The result is a regular 40,114,515-byte TZF7 file. The runtime has no dependency on the builder or the original model.

## Training

The [Mozilla Common Voice 17 Persian training split](https://huggingface.co/datasets/MohammadGholizadeh/common-voice-17-farsi/tree/2ed0b499964fb405b241d406de7b20b1e7e24145) supplied 17,872 distinct recordings after filtering. Training excluded validation and test speakers, clip paths and normalized prompts. Speed, echo, noise and bandwidth augmentation brought the total to 19,786 examples (21.96 hours). The references lacked Persian half-spaces. The base recognizer supplied their placement only for unambiguous training words with identical letters.

Four AdamW epochs updated only the acoustic projection using fixed TDT alignments, simulated INT8 quantization and a KL penalty on token and duration predictions against the base model. The acoustic encoder, vocabulary, predictor and output heads stayed fixed.

## Local evaluation

File recognition used beam 4 without hints. Word error rate (WER) and character error rate (CER) are percentages. Both models used the same scoring rules. Scoring normalizes Arabic letter variants and digits, removes punctuation, treats half-spaces as word boundaries for WER and ignores spaces for CER. These scores use different sampling and normalization from the project's published table.

| Speech | Clips | Base WER | Adapted WER | Base CER | Adapted CER |
| --- | ---: | ---: | ---: | ---: | ---: |
| [Spontaneous phone conversations](https://huggingface.co/datasets/shenasa/persian-colloquial-spontaneous-test/tree/434379cbe6c44e5cd5e66bd8a8704b0c580d41ba) | 40 | 14.630 | 13.875 | 5.558 | 5.098 |
| Common Voice 17 test | 10,559 | 18.606 | 18.427 | 2.802 | 2.685 |
| [FLEURS fa_ir](https://huggingface.co/datasets/google/fleurs/tree/70bb2e84b976b7e960aa89f1c648e09c59f894dd/data/fa_ir) | 871 | 7.055 | 7.493 | 2.315 | 2.571 |

The phone set from Akhavanpour and Mahdi (CC BY 4.0) covers 37 speakers and a narrow range of topics. There were 955 word edits versus 1,007 over 6,883 reference words. On FLEURS, 77 of the 94 additional word edits were on clips with digits in their references. These sets were examined during development. The results are exploratory and do not establish a general accuracy gain.
