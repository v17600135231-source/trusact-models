# Recognition Asset Manifest

This manifest records the assets currently present in the repository. A valid
hash proves file identity, not redistribution permission. The PP-OCRv5 mobile
ONNX files match official PaddlePaddle model revisions licensed under Apache-2.0.
The former unverified SAIDG bytes were removed and replaced by a traceable UER
CLUENER2020 INT8 ONNX build under the upstream UER-py Apache-2.0 terms.

| Asset | Version/source | Repository path | SHA-256 | Offline package location | Redistribution evidence |
|---|---|---|---|---|---|
| UER CLUENER2020 INT8 ONNX | `DrDavidH/firm-redact-uer-cluener2020-int8`, revision `4889e24d19fada0adf62a2fefc95d93fd57b3625`; converted from UER CLUENER2020 with opset 17 and ONNX Runtime QInt8 dynamic quantization | `ner/1.0.0/models/uer-cluener2020-int8.onnx` | `A6606DCC53BBEC754287C4D3588E69F8B8644928A1DBB852A0DEA04014154FF1` | `adapters/recognition/ner/1.0.0/models/` | **Verified Apache-2.0 upstream**; the UER-py Apache repository explicitly publishes its model zoo and links the CLUENER2020 fine-tuned weights. Conversion provenance and hashes are recorded in `runtime/UER-PY-NOTICE.txt`. |
| UER/BERT Chinese vocabulary | UER CLUENER2020 upstream, revision `cddd8fc233e373855a8c0a7f4b7eb83acb686a2b` | `ner/1.0.0/models/vocab.txt` | `45BBAC6B341C319ADC98A532532882E91A9CEFC0329AA57BAC9AE761C27B291C` | `adapters/recognition/ner/1.0.0/models/` | **Verified Apache-2.0 upstream**; exact bytes match the published UER vocabulary. See `runtime/UER-PY-NOTICE.txt`. |
| PP-OCRv5 mobile detector ONNX | PaddlePaddle `PP-OCRv5_mobile_det_onnx`, revision `e6f4fa85f00e168c862bc462aebca69eef9b3d3d` | `ocr/1.0.0/models/PP-OCRv5_mobile_det_onnx_infer/inference.onnx` | `A431985659DC921974177A95ADCFBB90FD9E51989A5E04D70D0B75F597B6E61D` | `adapters/recognition/ocr/1.0.0/models/` | **Verified Apache-2.0**; SHA-256 exactly matches the official PaddlePaddle Hugging Face LFS object. See `runtime/PADDLEOCR-NOTICE.txt`. |
| PP-OCRv5 mobile recognizer ONNX | PaddlePaddle `PP-OCRv5_mobile_rec_onnx`, revision `ed152b8b495f84de93cda5709d768548a9127622` | `ocr/1.0.0/models/PP-OCRv5_mobile_rec_onnx_infer/inference.onnx` | `DA72DC72CA4DC220DF0DFDE68C1DEDC31C58D3E76A25871122E5056227D50092` | `adapters/recognition/ocr/1.0.0/models/` | **Verified Apache-2.0**; SHA-256 exactly matches the official PaddlePaddle Hugging Face LFS object. See `runtime/PADDLEOCR-NOTICE.txt`. |
| ONNX Runtime | Repository runtime | `../../runtime/onnxruntime.dll` | `579B636403983254346A5C1D80BD28F1519CD1E284CD204F8D4FF41F8D711559` | `runtime/onnxruntime.dll` | `runtime/ONNXRUNTIME-LICENSE.txt`. |

Before packaging, recompute every hash, verify adapter self-tests offline, and
require a non-empty authoritative license reference for every model and
vocabulary. A missing or mismatched asset must make the corresponding
capability unavailable; it must never fall back to unprotected processing.
