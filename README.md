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

| Workflow | Model | Run (GitHub-hosted runner, 2026-12-18) | Result | What the action reported |
|---|---|---|---|---|
| healthy-model | BAAI/bge-small-en-v1.5 (`5c38ec7`) | [run 50285375260](https://github.com/ThakiCloud/thaki-model-doctor-action-demo/actions/runs/50285375260) | **pass** (`status=pass`, `exit-code=0`) | pooling cls + normalize as declared, lengths consistent at 512, 8 metadata files match their git blob ids |
| defective-model | prajjwal1/bert-tiny (`6f75de8`) | [run 50285375269](https://github.com/ThakiCloud/thaki-model-doctor-action-demo/actions/runs/50285375269) | **fail** (`status=fail`, `exit-code=1`, step red as intended) | `check-pooling` fail: no `modules.json`, default load is mean pooling without normalisation; `check-tokenizer` warn: no `model_max_length` |

License: Apache-2.0.
