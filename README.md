# thaki-model-doctor-action-demo

Runs [ThakiCloud/thaki-model-doctor](https://github.com/ThakiCloud/thaki-model-doctor) `@v0.2.0` as a GitHub Action
on GitHub-hosted runners against two public Hugging Face models. Metadata only: no weights are downloaded, no secrets
are used, and the workflows run with `permissions: contents: read`.

| Workflow | Model (revision) | Checks | Expected |
|---|---|---|---|
| [healthy.yml](.github/workflows/healthy.yml) | BAAI/bge-small-en-v1.5 (`5c38ec7`) | pooling, tokenizer, revision with `--expected-pooling cls --expected-normalize true --eval-max-length 512` | pass |
| [defective.yml](.github/workflows/defective.yml) | prajjwal1/bert-tiny (`6f75de8`) | pooling, tokenizer with `--expected-pooling cls` | **fail**: no `modules.json`, so sentence-transformers mean-pools it |

The defective workflow is supposed to be red: that is the action catching the defect.

## Results

RESULTS_PLACEHOLDER

License: Apache-2.0.
