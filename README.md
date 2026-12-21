# SVT-AV1-Tritium-FGS-Table-SRGB
SVT-AV1-Tritium FGS Table SRGB **ISO 400** through **6400** - 3840x2160p

Pipe from AVISynth to SvtAv1EncApp.exe 

[SVT-AV1-Tritium](https://github.com/Uranite/svt-av1-tritium)

[FGS tables used](https://github.com/nekotrix/AV1-Photon-Noise-Tables/tree/main/Photon-Noise-Tables)

```
avs2yuv_30.exe -depth 10 "input.avs" -o - | "J:\Tritium\SvtAv1EncApp.exe" -i stdin --crf 26 --preset 5 --scd 1 --hbd-mds 1 --profile high --fgs-table "J:\Tritium\Tables\3840x2160-SRGB-ISO6400.tbl" --enable-overlays 1 --enable-tf 0 --color-primaries 1 --enable-variance-boost 1 --transfer-characteristics 1 --matrix-coefficients 1 --input-depth 10 -b "D:\Video\output 10bit fgs table SRGB ISO6400.ivf"
```

```
Svt[info]: -------------------------------------------

Svt[info]: SVT [version]:       SVT-AV1-Tritium Encoder Lib v4.3.1-168-gdf7cd89cf "Ratchet"

Svt[info]: SVT [build]  :       Clang 22.1.8     64 bit

Svt[info]: LIB Build date: Dec 20 2026 04:46:11
Svt[info]: -------------------------------------------
Avs2YUV 0.30
Script file:    input.avs
Resolution:     3840x2160
Frames per sec: 24000/1001 (23.976)
Total frames:   522
Svt[info]: Level of Parallelism: 6
Svt[info]: Number of PPCS 300
Svt[info]: *[asm level on system : up to avx512icl]*
Svt[info]: *[asm level selected : up to avx512icl]*
Svt[info]: -------------------------------------------
Svt[info]: SVT [config]: high profile   tier Main       level (auto)
Svt[info]: SVT [config]: output format                                                  : IVF
Svt[info]: SVT [config]: width / height / fps numerator / fps denominator               : 3840 / 2160 / 24000 / 1001
Svt[info]: SVT [config]: bit-depth / color format / hdr                                 : 10 / YUV444 / 0
Svt[info]: SVT [config]: color primaries / transfer characts / matrix coeffs            : bt709 / bt709 / bt709
Svt[info]: SVT [config]: preset / tune / pred struct                                    : 5 / PSNR / random access
Svt[info]: SVT [config]: auto tiling / columns / rows                                   : 1 / 2 / 0
Svt[info]: SVT [config]: max / min gop size / mini-gop size / type                      : 241 / 33 / 32 / Closed GOP
Svt[info]: SVT [config]: BRC mode / rate factor                                         : CRF / 26.00
Svt[info]: SVT [config]: AQ mode / Variance Boost strength / octile / curve             : 2 / 2 / 5 / 0
Svt[info]: SVT [config]: quant. matrices min / max / chroma-min / chroma-max            : 4 / 15 / 8 / 15
Svt[info]: SVT [config]: sharpness / luminance-based QP bias                            : 1 / 0
Svt[info]: SVT [config]: QP scale compress strength                                     : 1.00
Svt[info]: SVT [config]: AC Bias Strength / TX Bias                                     : 1.00 / off
Svt[info]: SVT [config]: High Bit Depth Mode Decision setting                                   : 1
Svt[info]: SVT [config]: Noise Normalization Strength / adaptive filtering              : 1 / default tune (2)
Svt[info]: -------------------------------------------

- Encoding         Progress       Frames       FPS    Elapsed    Remain
- 452              [ 99.8%]       521/522      0.82   0:10:34    0:00:00
- Started:        Sun Dec 20 13:58:40 2026
- Finished:       Sun Dec 20 14:09:14 2026
- Elapsed:        0:10:34
  
**SUMMARY** -----------------------------------------------------------------
- Total Frames            Frame Rate              Byte Count              Bitrate
-          522            23.98 fps                 58278854              21414.49 kbps


*Average Speed*:          0.818 fps

*Total Encoding Time*:    637858 ms

*Total Execution Time*:   638190 ms

*Average Latency*:        46802 ms

*Max Latency*:            85759 ms
```

Ryzen 9 7950x

Radeon RX 7900XT
