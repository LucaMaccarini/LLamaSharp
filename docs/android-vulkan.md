# Build Android Vulkan (llama.cpp backend)

Questo branch genera, via GitHub Actions, librerie native `llama.cpp` per
Android arm64-v8a con backend **Vulkan** (`GGML_VULKAN=ON`) e backend CPU, plus
`llama-bench`/`llama-app` per verifica su dispositivo.

## Cosa produce la CI

Ogni push sul branch (oppure manuale via workflow_dispatch) compila il commit
`llama.cpp` pinnato nel submodule del branch e pubblica:

- `llamasharp-android-arm64-vulkan.zip`
  - `native/`: `libllama.so`, `libggml.so`, `libggml-base.so`, `libggml-cpu.so`,
    `libggml-vulkan.so`, `libmtmd.so`
  - `tools/`: `llama-bench`, `llama-cli`
  - `SHA256SUMS`

## Flag di compilazione

- Stessi flag CPU del branch `android-cpu-optimized` (armv8.6-a+i8mm+dotprod+fp16,
  pagine da 16 KB, OpenMP off) più `-DGGML_VULKAN=ON`.
- glslc (Vulkan-Shader-Tools) e SPIRV-Headers installati sul runner per la
  generazione degli shader; header Vulkan dal NDK.

## Uso

Le librerie vanno caricate come `AndroidNativeLibrary` (vedi branch
`android-cpu-optimized`). Per il backend Vulkan in LLamaSharp è necessario
caricare `libggml-vulkan.so` oltre alle altre.

Test su dispositivo (richiede SoC Mali/Adreno con driver Vulkan funzionante):

```bash
adb push package/tools/llama-bench /data/local/tmp/llama/
adb shell "cd /data/local/tmp/llama && ./llama-bench -m modello.gguf -p 512 -n 128 -r 1 -ngl 99"
adb shell "cd /data/local/tmp/llama && ./llama-bench -m modello.gguf -p 512 -n 128 -r 1 -ngl 0"
```

## Stato

- Build verificata solo in CI (non compilata localmente: l'antivirus aziendale
  blocca la produzione locale di binari).
- Da validare: caricamento su emulatore Android e poi su telefono reale
  (Xiaomi 15T, Mali-G720) con llama-bench; sanity del testo generato con
  llama-app a `-ngl 99`.