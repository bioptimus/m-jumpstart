# Sample inputs and outputs

Request and response samples for the M-Optimus-1 SageMaker model package on
AWS Marketplace. The Marketplace listing links to these folders.

| Folder | Contents |
|---|---|
| `input/real-time/` | One JSON request per file, for `invoke_endpoint` |
| `input/batch/` | JSON Lines, one request per line, for batch transform |
| `output/real-time/` | The endpoint's response to each real-time request (`<input>.out`) |
| `output/batch/` | Batch transform output, one response per input line (`<input>.out`) |

Files cover three request types: `m_predict_*` (gene expression prediction),
`m_embed_*` (tile embedding) and `tissue_seg_*` (tissue mask).

The outputs were produced by model package version **1.5.0**. From 1.5.0 on,
`prediction` outputs are continuous expression estimates rather than integers.
Apply `np.round(output)` to reproduce the integer values of earlier versions.
