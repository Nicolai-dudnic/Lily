# Чужие компоненты в составе Лили

Лили использует программы и библиотеки других авторов. Каждая распространяется на условиях своей лицензии; условия самой Лили (файл `УСЛОВИЯ.txt`) их не заменяют и не ограничивают. Изменения в этих компонентах Лили не вносит, если не сказано иное.

Пути указаны от папки программы. Папка ComfyUI находится в `%USERPROFILE%\AI Workspace Data\comfyui\app\ComfyUI_windows_portable` (ниже `<ComfyUI>`).

## В папке программы

| Компонент | Версия | Лицензия | Текст лицензии | Исходный код |
|---|---|---|---|---|
| Electron (вместе с Chromium и FFmpeg) | 43.4.1 | MIT; части Chromium и FFmpeg — свои, в том числе LGPL | `LICENSE`, `LICENSES.chromium.html` | https://github.com/electron/electron |
| Node.js | 24.16.0 | MIT и лицензии встроенных библиотек | `resources\app\runtime\node\LICENSE` | https://github.com/nodejs/node/tree/v24.16.0 |
| OpenCode | 2.7.0 | MIT | `resources\app\runtime\opencode\node_modules\opencode-ai\LICENSE` | https://github.com/sst/opencode |
| Lobe Icons (логотипы ИИ-сервисов; сами знаки принадлежат их владельцам) | 2.13.0 | MIT | `resources\app\assets\logos\LICENSE.txt` | https://github.com/lobehub/lobe-icons |
| Ollama | 0.40.26 | MIT; библиотеки видеокарт — свои | внутри `resources\app\runtime\ollama` | https://github.com/ollama/ollama |
| Git for Windows | 2.55.0.windows.5 | GPL-2.0; входящие в него программы — свои | `resources\app\runtime\git\LICENSE.txt` | https://github.com/git-for-windows/git/releases/tag/v2.55.0.windows.5 |
| Eclipse Temurin (OpenJDK) | 21.0.13 | GPL-2.0 с Classpath Exception | `resources\app\runtime\android-tools\java\NOTICE` и `java\legal` | https://github.com/adoptium/temurin-build и https://github.com/openjdk/jdk21u |
| jadx | 1.5.7 | Apache-2.0 | `resources\app\runtime\android-tools\jadx\LICENSE`, `NOTICE` | https://github.com/skylot/jadx |
| Desktop Touch MCP | 2.4.6 | MIT | внутри `resources\app\installer\payload\desktop-touch` | https://github.com/Harusame64/desktop-touch-mcp |
| 7zip-bin (7-Zip) | 5.2.0 | пакет — MIT; 7-Zip — LGPL-2.1 | https://www.7-zip.org/license.txt | https://github.com/develar/7zip-bin, https://www.7-zip.org |
| resvg-js | 2.6.2 | MPL-2.0 | https://www.mozilla.org/MPL/2.0/ | https://github.com/yisibl/resvg-js |

## ComfyUI (картинки и видео)

| Компонент | Версия | Лицензия | Текст лицензии | Исходный код |
|---|---|---|---|---|
| ComfyUI | 0.48.0 | GPL-3.0 | `<ComfyUI>\ComfyUI\LICENSE` | https://github.com/comfyanonymous/ComfyUI |
| ComfyUI-Impact-Pack | 8.28.3 | GPL-3.0 | `<ComfyUI>\ComfyUI\custom_nodes\ComfyUI-Impact-Pack\LICENSE.txt` | https://github.com/ltdrdata/ComfyUI-Impact-Pack |
| ComfyUI_UltimateSDUpscale | 1.7.2 | GPL-3.0 | `<ComfyUI>\ComfyUI\custom_nodes\ComfyUI_UltimateSDUpscale\LICENSE` | https://github.com/ssitu/ComfyUI_UltimateSDUpscale |
| ComfyUI-GGUF | коммит 6ea2651 | Apache-2.0 | `<ComfyUI>\ComfyUI\custom_nodes\ComfyUI-GGUF\LICENSE` | https://github.com/city96/ComfyUI-GGUF |
| Ultralytics YOLO | 8.4.147 | AGPL-3.0 | `<ComfyUI>\python_embeded\Lib\site-packages\ultralytics-8.4.147.dist-info` | https://github.com/ultralytics/ultralytics/tree/v8.4.147 |
| stable-diffusion.cpp и его библиотеки | — | MIT и другие | `<ComfyUI>\ComfyUI\custom_nodes\Lily-Qwen21\runtime\bin\*.txt` | https://github.com/leejet/stable-diffusion.cpp |
| Python | 3.13.14 | PSF License | `<ComfyUI>\python_embeded\LICENSE.txt` | https://www.python.org/downloads/source/ |
| Пакеты Python (PyTorch, PyAV с FFmpeg и другие) | — | у каждого своя | папки `*.dist-info` в `<ComfyUI>\python_embeded\Lib\site-packages` (часть текстов в `licenses.zip`) | страницы пакетов на https://pypi.org |

Дополнение `Lily-YOLO-Detector` (часть Лили) использует Ultralytics YOLO и распространяется на условиях AGPL-3.0. Его исходный код — это файлы `.py` в `<ComfyUI>\ComfyUI\custom_nodes\Lily-YOLO-Detector`.

## Голос

Папка `%USERPROFILE%\AI Workspace Data\LilyVoice` (ниже `<Voice>`).

| Компонент | Версия | Лицензия | Текст лицензии | Источник |
|---|---|---|---|---|
| Pokka (озвучка): пакет pokka-tts и веса | 1.2.0, веса v1.1 | Apache-2.0 | `<Voice>\pokka\model\LICENSE` | https://github.com/bgub/pokka |
| Русские голоса Pokka из записей FLEURS-R, © Google | ru, ru-f | CC BY 4.0 | https://creativecommons.org/licenses/by/4.0/ | https://huggingface.co/datasets/google/fleurs-r |
| Kyutai Mimi (в составе Pokka), © Kyutai | — | CC BY 4.0 | https://creativecommons.org/licenses/by/4.0/ | https://huggingface.co/kyutai/mimi |
| Silero VAD | — | MIT | https://github.com/snakers4/silero-vad/blob/master/LICENSE | https://github.com/snakers4/silero-vad |
| GigaAM v4 (распознавание речи), © Сбер; сборка ONNX istupakov | v4 | MIT | https://huggingface.co/istupakov/gigaam-v4-onnx/blob/main/LICENSE.txt | https://github.com/salute-developers/GigaAM |
| ONNX Runtime | 1.32.0 | MIT | `<Voice>\lib\onnxruntime-*.dist-info` | https://github.com/microsoft/onnxruntime |
| onnx-asr | 0.14.0 | MIT | `<Voice>\lib\onnx_asr-*.dist-info` | https://github.com/istupakov/onnx-asr |
| num2words | 0.5.14 | LGPL | `<Voice>\lib\num2words-*.dist-info` | https://github.com/savoirfairelinux/num2words |
| silero-stress | 1.5 | MIT | `<Voice>\lib\silero_stress-*.dist-info` | https://github.com/snakers4/silero-stress |
| flatbuffers, protobuf, docopt | — | Apache-2.0, BSD-3-Clause, MIT | `<Voice>\lib\*.dist-info` | страницы пакетов на https://pypi.org |

Голоса и веса Pokka распространяются без изменений.

## Прочее

- Библиотеки Microsoft Visual C++ (`vcruntime140*.dll`, `msvcp140*.dll` и другие) распространяются на условиях Microsoft: https://visualstudio.microsoft.com/license-terms/
- Кроме голосовых (раздел «Голос»), модели в установщик не входят. Они скачиваются отдельно, и у каждой своя лицензия: проверьте её перед использованием, особенно не личным.
