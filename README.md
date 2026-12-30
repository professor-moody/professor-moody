# Nathan (`m00dy` / `@professor-moody`)

I am Nathan (`m00dy`), a security researcher and penetration tester focused on **AI/ML runtime security**, **binary format and parser verification**, **weight-space analysis**, and **adversarial tradecraft simulation**.

My work centers on finding memory-safety, type-confusion, integer-overflow, and deserialization defects across the native C, C++, and Rust software stack that loads and executes machine learning models and binary containers, alongside building open-source tooling for red-team infrastructure, post-exploitation research, and defensive telemetry validation.

- **Notebook & Writing:** [m00dy.sh](https://m00dy.sh)
- **Public Advisories & Patch Map:** [m00dy.sh/advisories](https://m00dy.sh/advisories)
- **The Unchecked Atlas:** [unchecked.sh](https://unchecked.sh)
- **GitHub:** [github.com/professor-moody](https://github.com/professor-moody)

---

## Research & Open-Source Projects

### AI/ML Security & Parser Verification
- **[Secant](https://github.com/professor-moody/secant)** ([Docs](https://professor-moody.github.io/secant/)) - Rust and Python toolkit for **Weight-Space Programming (WSP)** covering zero-evaluation spectral weight auditing (`secant inspect` / `read`), multi-subspace Gram-Schmidt composition with closed-form Target-Shift Calibration (`secant compose`), zero-copy `mmap` plus `Q8_0` and `Q4_K` block-aligned quantized surgery (`secant patch` / `quant patch`), preload spectral sanitization, and subspace-locked LoRA micro-training (`ProjectThenHealLinear`).
- **Crucible** ([Docs](https://professor-moody.github.io/crucible/)) - Structure-aware grammar, static contract synthesis, and mutation framework for ML model and binary container formats (`GGUF`, `ONNX`, `SafeTensors`, `TFLite`, `Core ML milblob/mlpackage`, `Protobuf/upb`, `FlatBuffers/FlexBuffers`, `ISOBMFF`, `PNG`, `RESP`) pairing field-coupled Rust FFI mutators with sanitizer-instrumented harnesses, differential oracles, and stack-hash crash deduplication.
- **[The Unchecked Atlas](https://unchecked.sh)** - Interactive vulnerability research atlas mapping parser boundaries, container deserialization hazards, and native runtime memory-safety invariants across modern systems and ML stacks.

### Adversarial Tradecraft, Emulation & Infrastructure
- **[scorch](https://github.com/professor-moody/scorch)** (`47★`) & **[ludus_scorch](https://github.com/professor-moody/ludus_scorch)** (`19★`) - Cross-platform offensive security toolkit for Microsoft System Center Orchestrator (SCORCH) covering security assessment, API enumeration, credential extraction, and runbook execution, paired with its [Ludus](https://ludus.cloud) Ansible collection for automated lab deployment.
- **[ludus_litterbox_role](https://github.com/professor-moody/ludus_litterbox_role)** (`21★`) - Ludus Ansible role for deploying the LitterBox static/dynamic malware analysis and payload testing sandbox on Windows lab VMs.
- **[halo-forge](https://github.com/professor-moody/halo-forge)** (`10★`) - Cross-vendor local finetuning workstation supporting SFT, CPT, DPO, GRPO, and RAFT with verifier-grounded rewards and runtime-qualified accelerator paths.
- **[aipostex](https://github.com/professor-moody/aipostex)** (`6★`), **[aipostex-templates](https://github.com/professor-moody/aipostex-templates)** & **[aipostex-lab](https://github.com/professor-moody/aipostex-lab)** - Single-binary Go AI infrastructure offensive security framework (`131` templates, `20` exploit modules) targeting LLM gateways, model registries, inference servers, vector databases, Jupyter notebooks, and MCP tool servers, alongside its reproducible test lab.
- **hemlock** - Portable Go RAG pipeline poisoning document generator for authorized security assessments (operationalizing PoisonedRAG and PhantomText across 11 document formats, 63 hiding techniques, 75 payload templates, and 4 framework validators for LangChain, LlamaIndex, Unstructured.io, and Haystack).

---

## Accepted Upstream Contributions & Published Advisories

### Landed Upstream Patches: 74 authored changes landed (58 GitHub merges and 16 mirror landings), excluding 1 rolled-back PR, plus 21 maintainer fixes across 33 repositories
- **ML Runtimes, Compilers, Serialization & Tokenizers:**
  - [`tensorflow/tensorflow`](https://github.com/tensorflow/tensorflow/pulls?q=is%3Apr+author%3Aprofessor-moody+is%3Amerged) (19 merged PRs across `core/framework`, `core/kernels`, `core/grappler`, `core/saved_model`, `core/util/tensor_bundle`, and `core/lib/jpeg`/`webp`: `#130078`, `#129866`, `#129806`, `#129804`, `#129690`, `#129689`, `#129688`, `#129671`, `#129663`, `#129658`, `#129657`, `#129654`, `#129627`, `#129626`, `#129620`, `#129613`, `#129516`, `#129508`, `#129495`)
  - [`google-ai-edge/LiteRT`](https://github.com/google-ai-edge/LiteRT) (3 maintainer-merged Copybara fixes: [`#8609`](https://github.com/google-ai-edge/LiteRT/issues/8609) / [`b45ae32d4db2`](https://github.com/google-ai-edge/LiteRT/commit/b45ae32d4db27c81659b2913fe70c32d5780736b), [`#11093`](https://github.com/google-ai-edge/LiteRT/issues/11093) / [`d3e09a202588`](https://github.com/google-ai-edge/LiteRT/commit/d3e09a202588f55addc38e5630367cc9128bbba8), and [`#11084`](https://github.com/google-ai-edge/LiteRT/issues/11084) / [`9511fe15ba27`](https://github.com/google-ai-edge/LiteRT/commit/9511fe15ba27fe7f5c79b36807915820d34cf46f))
  - [`protocolbuffers/protobuf`](https://github.com/protocolbuffers/protobuf/commits/main?author=professor-moody) (9 merged Protobuf PRs via Copybara, primarily in the `upb` C runtime, across arena sizing, MiniTable layout counters, extension arrays, and ProtoJSON codecs: `#31236`, `#31128`, `#31104`, `#31097`, `#31010`, `#30959`, `#30958`, `#30787`, `#30785`)
  - [`openxla/xla`](https://github.com/openxla/xla/commits/main?author=professor-moody) (5 merged PRs via Copybara across `xla/service` and `xla/tsl/lib/io`: `#52787`, `#52698`, `#52513`, `#52416`, `#51992`)
  - [`microsoft/onnxruntime`](https://github.com/microsoft/onnxruntime/pull/33517) (`#33517`, plus maintainer-merged fix `#28751`)
  - [`onnx/onnx`](https://github.com/onnx/onnx/pull/8037) (maintainer-merged fix `#8037` for `CVE-2026-14647`)
  - [`iree-org/iree`](https://github.com/iree-org/iree/pulls?q=is%3Apr+author%3Aprofessor-moody+is%3Amerged) (2 merged PRs: `#25561`, `#25088`)
  - [`google/sentencepiece`](https://github.com/google/sentencepiece/pull/1368) (`#1368`)
  - [`EricLBuehler/mistral.rs`](https://github.com/EricLBuehler/mistral.rs/pulls?q=is%3Apr+author%3Aprofessor-moody+is%3Amerged) (`#2495`, plus maintainer-merged fix `#2282` for `CVE-2026-75090`)
  - [`leejet/stable-diffusion.cpp`](https://github.com/leejet/stable-diffusion.cpp/pull/1750) (`#1750`, plus maintainer-merged fixes `#1832` and `#1404`)
  - [`sonos/tract`](https://github.com/sonos/tract/pull/2425) (`#2425`, plus maintainer-merged fixes `#2413` for `CVE-2026-75093` and `#2411` for `CVE-2026-133616`)
  - [`turboderp-org/exllamav3`](https://github.com/turboderp-org/exllamav3/pull/310) (`#310`)
  - [`mozilla-ai/llamafile`](https://github.com/mozilla-ai/llamafile/pull/1039) (`#1039`, plus maintainer-merged fix `#1044` for `CVE-2026-133498`)
  - [`ollama/ollama`](https://github.com/ollama/ollama/pull/17062) (maintainer-merged fixes [`#17062`](https://github.com/ollama/ollama/pull/17062) for `CVE-2026-86289` and [`#19849`](https://github.com/ollama/ollama/pull/19849))
  - [`ModelCloud/GPTQModel`](https://github.com/ModelCloud/GPTQModel/pull/2950) (maintainer-merged fix `#2950` for `CVE-2026-86288`)
  - [`ml-explore/mlx`](https://github.com/ml-explore/mlx/pull/4179) (maintainer-merged GGUF bounds fix `#4179`)
- **Vector Indexes & Columnar Storage:**
  - [`facebookresearch/faiss`](https://github.com/facebookresearch/faiss/pull/5764) (`#5764`)
  - [`lance-format/lance`](https://github.com/lance-format/lance/pull/8138) (`#8138`)
  - [`unum-cloud/USearch`](https://github.com/unum-cloud/USearch/pull/776) (`#776`)
- **Computer Vision, Image/3D Codecs, Text Shaping & OCR:**
  - [`opencv/opencv`](https://github.com/opencv/opencv/pulls?q=is%3Apr+author%3Aprofessor-moody+is%3Amerged) (13 merged PRs: `#31933`, `#31853`, `#31817`, `#31731`, `#31730`, `#31729`, `#30841`, `#30577`, `#30543`, `#30542`, `#30390`, `#30262`, `#30261`) & [`opencv/opencv_extra`](https://github.com/opencv/opencv_extra/pulls?q=is%3Apr+author%3Aprofessor-moody+is%3Amerged) (5 merged PRs: `#1507`, `#1452`, `#1444`, `#1431`, `#1430`)
  - [`harfbuzz/harfbuzz`](https://github.com/harfbuzz/harfbuzz/pulls?q=is%3Apr+author%3Aprofessor-moody+is%3Amerged) (OpenType text shaping: `#6563`, `#6557`, `#6556`, plus maintainer-merged fixes `#6546` and `#6542`)
  - [`tesseract-ocr/tesseract`](https://github.com/tesseract-ocr/tesseract/pulls?q=is%3Apr+author%3Aprofessor-moody+is%3Amerged) (OCR: `#4671`, `#4670`)
  - [`pnggroup/libpng`](https://github.com/pnggroup/libpng/pull/973) (APNG sequential reader: `#973`)
  - [`libjpeg-turbo/libjpeg-turbo`](https://github.com/libjpeg-turbo/libjpeg-turbo/commit/effa07cd3effe0d9fba1245606086b6d1dab31cf) (reported, maintainer-landed fix [`effa07cd3eff`](https://github.com/libjpeg-turbo/libjpeg-turbo/commit/effa07cd3effe0d9fba1245606086b6d1dab31cf): uninitialized read in 2-pass quantization on `vsf=4`, `nsl=2`, `h=n*4-1` originating in libjpeg v5)
  - [`python-pillow/Pillow`](https://github.com/python-pillow/Pillow/pull/10500) (`#10500`)
  - [`google/filament`](https://github.com/google/filament/pull/10644) (`#10644`)
  - [`libjxl/libjxl`](https://github.com/libjxl/libjxl/pull/5075) (JPEG XL codec: `#5075`)
  - [`alembic/alembic`](https://github.com/alembic/alembic/pull/513) (maintainer-merged rework [`#513`](https://github.com/alembic/alembic/pull/513) of our PR [`#511`](https://github.com/alembic/alembic/pull/511): null `IDataPtr` check in Ogawa `ReadDimensions`)
- **Web Servers & Core Network Infrastructure:**
  - [`apache/httpd`](https://github.com/apache/httpd/pull/1117) (`mod_ssl` OID leak fix merged to trunk: [`#1117`](https://github.com/apache/httpd/pull/1117) / [`be134ae7260c`](https://github.com/apache/httpd/commit/be134ae7260c))
  - [`warmcat/libwebsockets`](https://github.com/warmcat/libwebsockets/commit/40862089189cd78ce36eea360aaa439364df6107) (maintainer-landed fix [`40862089189c`](https://github.com/warmcat/libwebsockets/commit/40862089189cd78ce36eea360aaa439364df6107) on `main` & `v5.1-stable` with `Reported-by:`: 224-byte OpenSSL `EVP_PKEY_encrypt` heap buffer overwrite in `lws_jwe_encrypt_rsa_aes_gcm`)
- **Accessibility, Smart Cards & System Services:**
  - [`OpenSC/OpenSC`](https://github.com/OpenSC/OpenSC/pull/4016) (`cryptoflex-tool`: `bn2cf()` bounds check and OpenSSL `< 3.0` RSA lookup fix, [`#4016`](https://github.com/OpenSC/OpenSC/pull/4016))
  - [`brltty/brltty`](https://github.com/brltty/brltty/commit/175011088fe961b2c44cf2a5a386e7669ae55c87) (maintainer-landed fix [`175011088fe9`](https://github.com/brltty/brltty/commit/175011088fe961b2c44cf2a5a386e7669ae55c87): AtSpi2 screen driver D-Bus reply type checks)

### Assigned CVEs, Published GHSAs & CERT/CC Vulnerability Notes (27 Assigned CVEs + 3 CERT/CC `VU#` Advisories)
- **[GHSA-45c2-8qgc-cgpc](https://github.com/onnx/onnx/security/advisories/GHSA-45c2-8qgc-cgpc)** (`onnx/onnx`) - `GatherND` shape inference (opsets 11 to 13) reads out of bounds on negative `batch_dims` or indices dimensions (published 2026-12-21).
- **[GHSA-3fpw-82j5-x94q](https://github.com/OpenPrinting/libcupsfilters/security/advisories/GHSA-3fpw-82j5-x94q)** (`OpenPrinting/libcupsfilters`) - Missing D-Bus reply argument type checks in `cupsfilters/colord.c` cause arbitrary pointer dereference / SEGV (published 2026-12-18).
- **[GHSA-35qm-4cfc-chfh](https://github.com/iree-org/iree/security/advisories/GHSA-35qm-4cfc-chfh)** (`iree-org/iree`) - Unchecked GGUF alignment allows out-of-bounds reads via crafted parameter files (published 2026-12-15).
- **[CVE-2026-115571](https://github.com/leejet/stable-diffusion.cpp/pull/1832)** (`leejet/stable-diffusion.cpp`) - Signed-to-unsigned wrap in pickle `storage_offset` bounds calculation (CVE assigned; fixed upstream in [`#1832`](https://github.com/leejet/stable-diffusion.cpp/pull/1832), advisory pending maintainer publication).
- **[GHSA-5m7m-fgmv-4pfx](https://github.com/vllm-project/vllm/security/advisories/GHSA-5m7m-fgmv-4pfx)** (`vllm-project/vllm`) - Malformed P2P `kv_transfer_params` role terminates `EngineCore` (`v0.35.0`).
- **[GHSA-x3cx-p52g-p5q7](https://github.com/VowpalWabbit/vowpal_wabbit/security/advisories/GHSA-x3cx-p52g-p5q7)**, **[GHSA-q2hj-ggqm-4g62](https://github.com/VowpalWabbit/vowpal_wabbit/security/advisories/GHSA-q2hj-ggqm-4g62)**, **[GHSA-9463-43mc-xhc6](https://github.com/VowpalWabbit/vowpal_wabbit/security/advisories/GHSA-9463-43mc-xhc6)** & **[GHSA-9cm9-qvp3-c2v4](https://github.com/VowpalWabbit/vowpal_wabbit/security/advisories/GHSA-9cm9-qvp3-c2v4)** (`VowpalWabbit/vowpal_wabbit`) - Model-loader defects: heap out-of-bounds write from a file-controlled interaction length copied into a fixed 512-byte header buffer, integer-overflow-driven heap out-of-bounds write in MWT state loading, a release-build crash on crafted GD resume state, and a heap over-read from unterminated persisted options.
- **[GHSA-xv6q-pfc5-4vf3](https://github.com/LostRuins/koboldcpp/security/advisories/GHSA-xv6q-pfc5-4vf3)** (`LostRuins/koboldcpp`) - Three tensor-name validation defects cause out-of-bounds pointer accesses during TTS model loading.
- **[CVE-2026-124959 / CERT/CC VU#681158](https://www.cve.org/CVERecord?id=CVE-2026-124959)** (`nmslib/hnswlib` & `spotify/voyager`) - Heap out-of-bounds write during HNSW index deserialization when header capacity invariants are violated ([write-up](https://m00dy.sh/notes/when-an-hnsw-index-lies-about-its-capacity)).
- **[CVE-2026-132615 / CERT/CC VU#162455](https://www.cve.org/CVERecord?id=CVE-2026-132615)** (`ggml-org/llama.cpp`) - Cross-client uninitialized heap memory disclosure via `GET_TENSOR` in `ggml-rpc` (`#20832`, [write-up](https://m00dy.sh/notes/when-a-shared-rpc-server-hands-back-uncleared-heap)).
- **[CVE-2026-133498](https://www.cve.org/CVERecord?id=CVE-2026-133498)** (`mozilla-ai/llamafile`) - Declared zip entry size wraparound and out-of-bounds read in `llamafile_open_zip` ([`#1038`](https://github.com/mozilla-ai/llamafile/issues/1038), [`#1039`](https://github.com/mozilla-ai/llamafile/pull/1039), [`#1044`](https://github.com/mozilla-ai/llamafile/pull/1044)).
- **[CVE-2026-133621](https://www.cve.org/CVERecord?id=CVE-2026-133621)** (`shader-slang/slangpy`) - Heap out-of-bounds read in vendored `tinyexr::DecodePixelData` on truncated OpenEXR scanlines ([`#1239`](https://github.com/shader-slang/slangpy/pull/1239)).
- **[CVE-2026-133610](https://www.cve.org/CVERecord?id=CVE-2026-133610)** (`antirez/gguf-tools`) - Unchecked tensor data offset out-of-bounds read in `gguf_get_tensor` ([`#33`](https://github.com/antirez/gguf-tools/pull/33)).
- **[CVE-2026-133612](https://www.cve.org/CVERecord?id=CVE-2026-133612)** (`SqueezeAILab/SqueezeLLM`) & **[CVE-2026-133499](https://www.cve.org/CVERecord?id=CVE-2026-133499)** (`Vahe1994/AQLM`) - Unchecked quantized index GPU out-of-bounds write in CUDA matvec ([`#77`](https://github.com/SqueezeAILab/SqueezeLLM/issues/77)) and GPU out-of-bounds read in Triton dequantization ([`#191`](https://github.com/Vahe1994/AQLM/issues/191)).
- **[CVE-2026-70659](https://github.com/leejet/stable-diffusion.cpp/security/advisories/GHSA-6q7q-2v9c-x8m7)** (`leejet/stable-diffusion.cpp`) - `imatrix` loader heap out-of-bounds write (`GHSA-6q7q-2v9c-x8m7`, [`#1750`](https://github.com/leejet/stable-diffusion.cpp/pull/1750)).
- **[CVE-2026-84286 / CERT/CC VU#369611](https://kb.cert.org/vuls/id/369611)** (`turboderp-org/exllamav3`) & **[CVE-2026-116502](https://github.com/turboderp-org/exllamav2/issues/817)** (`turboderp-org/exllamav2`) - Out-of-bounds CUDA function-pointer dispatch ([`#310`](https://github.com/turboderp-org/exllamav3/pull/310)) and quantized `g_idx` heap out-of-bounds write.
- **[CVE-2025-66455](https://github.com/InternLM/lmdeploy/security/advisories/GHSA-2vh9-42vm-xmv2)** (`InternLM/lmdeploy`) - Pre-auth untrusted pickle deserialization in Distributed Serving (`GHSA-2vh9-42vm-xmv2`).
- **[CVE-2026-14647](https://www.cve.org/CVERecord?id=CVE-2026-14647)** (`onnx/onnx`) - Heap out-of-bounds read in ONNX convolution shape inference ([`#8037`](https://github.com/onnx/onnx/pull/8037)).
- **[CVE-2026-86288](https://www.cve.org/CVERecord?id=CVE-2026-86288)** (`ModelCloud/GPTQModel`) - GPU out-of-bounds read from unchecked `g_idx` in Triton dequantization ([`#2950`](https://github.com/ModelCloud/GPTQModel/pull/2950)).
- **[CVE-2026-86289](https://www.cve.org/CVERecord?id=CVE-2026-86289)** (`ollama/ollama`) - Integer-underflow panic in GGUF v1 string parsing ([`#17062`](https://github.com/ollama/ollama/pull/17062)).
- **[CVE-2026-75090](https://www.cve.org/CVERecord?id=CVE-2026-75090)** (`EricLBuehler/mistral.rs`) & **[CVE-2026-75093](https://www.cve.org/CVERecord?id=CVE-2026-75093)** / **[CVE-2026-133616](https://www.cve.org/CVERecord?id=CVE-2026-133616)** (`sonos/tract`) - GGUF token-ID vocabulary out-of-bounds panic ([`#2282`](https://github.com/EricLBuehler/mistral.rs/pull/2282)), raw tensor extent mismatch panic ([`#2413`](https://github.com/sonos/tract/pull/2413)), and `Gemm` operand arity out-of-bounds panic ([`#2411`](https://github.com/sonos/tract/pull/2411)).
- **[CVE-2026-78147](https://www.cve.org/CVERecord?id=CVE-2026-78147)**, **[CVE-2026-78148](https://www.cve.org/CVERecord?id=CVE-2026-78148)**, **[CVE-2026-86317](https://www.cve.org/CVERecord?id=CVE-2026-86317)**, **[CVE-2026-17500](https://www.cve.org/CVERecord?id=CVE-2026-17500)**, **[CVE-2026-17501](https://www.cve.org/CVERecord?id=CVE-2026-17501)** & **[CVE-2026-18581](https://www.cve.org/CVERecord?id=CVE-2026-18581)** (`ggml-org/llama.cpp`) - `ggml-rpc`, JSON-schema grammar, and template parser vulnerabilities.
- **[CVE-2026-10298](https://www.cve.org/CVERecord?id=CVE-2026-10298)**, **[CVE-2026-17512](https://www.cve.org/CVERecord?id=CVE-2026-17512)** & **[CVE-2026-17513](https://www.cve.org/CVERecord?id=CVE-2026-17513)** (`ggml-org/whisper.cpp`) - Heap out-of-bounds read, null dereference, and reachable assertions in model/audio parsing.
