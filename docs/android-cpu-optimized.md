# Build Android CPU ottimizzata (LLamaSharp backend)

Questo branch genera, via GitHub Actions, librerie native `llama.cpp` ottimizzate
per Android arm64-v8a, pensate per essere usate come * AndroidNativeLibrary*
dall'app MAUI al posto (o in aggiunta) del backend Android del pacchetto NuGet
ufficiale.

## Cosa produce la CI

Ogni push sul branch (oppure manuale via workflow_dispatch) compila il commit
`llama.cpp` pinnato nel submodule del branch e pubblica un artifact:

- `llamasharp-android-arm64-cpu-optimized.zip`
  - `native/`: `libllama.so`, `libggml.so`, `libggml-base.so`, `libggml-cpu.so`,
    `libmtmd.so`
  - `tools/`: `llama-bench`, `llama-app` (binari Android, da pushare su
    dispositivo per benchmark e sanity test)
  - `SHA256SUMS` (verifica che le librerie caricate siano queste)
- artifact separato con gli SHA256 (comodo per il changelog/report)

## Flag di compilazione

- `-DANDROID_ABI=arm64-v8a -DANDROID_PLATFORM=android-28`
- `-DCMAKE_BUILD_TYPE=Release -DGGML_NATIVE=OFF`
- `-DGGML_CPU_ARM_ARCH=armv8.6-a+i8mm+dotprod+fp16` (richiede SoC armv8.6+;
  su SoC più vecchi le librerie NON partiranno: usare il backend ufficiale)
- `-DGGML_OPENMP=OFF -DGGML_LLAMAFILE=OFF`
- `-DBUILD_SHARED_LIBS=ON`
- allineamento a pagine da 16 KB: `-Wl,-z,max-page-size=16384`

## Uso nell'app

Pushare i `.so` nella cartella libs Android del progetto MAUI e referenziarli
come `AndroidNativeLibrary`, come già fatto in AppMuseo:

```xml
<ItemGroup>
  <AndroidNativeLibrary Include="Libs\android\arm64-v8a\*.so"
                        Abi="arm64-v8a" Link="lib\arm64-v8a\%(RecursiveDir)%(FileName)%(Extension)" />
</ItemGroup>
```

## Aggiornamento

Per rigenerare i pacchetti dopo un aggiornamento del fork (nuovo submodule
llama.cpp o nuovo tag LLamaSharp): fare `git fetch upstream`, allineare questo
branch a `upstream/master` e pushare — la CI riparte automaticamente.

## Stato note

- Le librerie prodotte da questo branch sono state misurate su Xiaomi 15T
  (Dimensity 8400 Ultra): prefill ~120-137 t/s vs ~3,4 t/s del baseline
  ufficiale (-t 4/-t 8, benchmark blando).
- Nota: in-app (audioguida MAUI) il crash iniziale non è ancora stato
  attribuito a una causa certa; le librerie funzionano da llama-bench/llama-cli.