# folio-asr-files

Folio 회의 자막 기록 확장(받아쓰기 실험판)의 `setup.exe`가 내려받는 공개 프로그램과 모델입니다. 회사 자료는 없습니다.
setup은 `raw.githubusercontent.com`에서 받아 SHA-256으로 확인한 뒤 씁니다. GitHub은 100MB 넘는 파일을 저장소에 두지 못해 모델은 `funasr/`에 95MiB 조각 9개(`.part1`~`.part9`)로 나눠 두었고, setup이 이어 붙인 뒤 전체 해시를 봅니다. 손으로 합치려면 `copy /b part1+part2+…+part9 Fun-ASR-MLT-Nano-2512-Q8_0.gguf`.

| 파일 | 크기 (바이트) | SHA-256 | 출처와 라이선스 |
|---|---|---|---|
| `folio-transcribe-win-x64.zip` | 3,037,709 | `401aefc3979d4abf9ee11ed26c759491a72c6ae0f585fc7f97a7e23ca1c67b08` | [transcribe.cpp](https://github.com/handy-computer/transcribe.cpp) 커밋 fcdf11ce를 소스에서 Windows x64용으로 빌드 (MIT). 안에 LICENSE.txt, THIRD-PARTY-LICENSES.md |
| `Fun-ASR-MLT-Nano-2512-Q8_0.gguf` | 891,271,392 | `419d350b220d5a1d398740ec1511c8ea751517f2157043a73a399b76b60f21e4` | [handy-computer/Fun-ASR-MLT-Nano-2512-gguf](https://huggingface.co/handy-computer/Fun-ASR-MLT-Nano-2512-gguf) 그대로. 원 모델 [FunAudioLLM/Fun-ASR-MLT-Nano-2512](https://huggingface.co/FunAudioLLM/Fun-ASR-MLT-Nano-2512) (Alibaba Group). [FUNASR-MODEL-LICENSE.txt](FUNASR-MODEL-LICENSE.txt) (FunASR Model License 1.1), 변환 내역 [FUNASR-NOTICE.txt](FUNASR-NOTICE.txt) |
| `folio-diar-win-x64.zip` | 45,641,290 | `4f0f8c475740ce6592f7faed848afc5630bceadac7f90cc3428e409a10a89ff3` | sherpa-onnx 2.0.3 (Apache-2.0), pyannote segmentation-3.0 (MIT), NeMo TitaNet small (CC-BY-4.0)의 공식 파일 그대로. 출처는 안의 README.txt |
| `diar/sherpa-onnx-v2.0.3-win-x64-shared-MT-Release-no-tts.tar.bz2` | 30,850,705 | `e1536db1fcd1dde829f3cf26dfdbf60909aee6984983f6cd16b03b1352ac43fc` | [k2-fsa/sherpa-onnx v2.0.3](https://github.com/k2-fsa/sherpa-onnx/releases/tag/v2.0.3) 배포 파일 그대로 (Apache-2.0) |
| `diar/sherpa-onnx-pyannote-segmentation-3-0.tar.bz2` | 6,958,444 | `24615ee884c897d9d2ba09bb4d30da6bb1b15e685065962db5b02e76e4996488` | [sherpa-onnx speaker-segmentation-models](https://github.com/k2-fsa/sherpa-onnx/releases/tag/speaker-segmentation-models) 그대로. 원 모델 pyannote/segmentation-3.0 (MIT) |
| `diar/nemo_en_titanet_small.onnx` | 40,257,283 | `ad4a1802485d8b34c722d2a9d04249662f2ece5d28a7a039063ca22f515a789e` | [sherpa-onnx speaker-recongition-models](https://github.com/k2-fsa/sherpa-onnx/releases/tag/speaker-recongition-models) 그대로. 원 모델 NVIDIA NeMo TitaNet small (CC-BY-4.0) |
| `folio-live-win-x64.zip` | 9,552,125 | `62f0b1dcf9c3fb455b977fba77213f9e60b55e87e46d261db3b726cf3e6b08d9` | 실시간 받아쓰기. sherpa-onnx v2.0.3 공식 배포의 `sherpa-onnx-online-websocket-server.exe`와 onnxruntime DLL (Apache-2.0, MIT), [kangkyu/icefall-asr-ko-streaming-zipformer-174m](https://huggingface.co/kangkyu/icefall-asr-ko-streaming-zipformer-174m)의 decoder·joiner·tokens (Apache-2.0) 그대로. 출처는 안의 README.txt |
| `encoder-epoch-99-avg-1-chunk-32-left-128.int8.onnx` | 156,838,446 | `d07cbf5198c8c6d41108cc9c9e057b0a3591846867b6a4d2e283add3bbb84413` | 같은 Hugging Face 저장소 그대로. `live/`에 조각 2개(`.part1` 8cbbffbb…, `.part2` 991aa6a0…) |

`diar/`의 세 파일은 `folio-diar-win-x64.zip`을 받지 못할 때 setup이 대신 받는 원본입니다.
