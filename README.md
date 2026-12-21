

## Mobile AR asset optimization

The live page references local regional assets and loads models only when a
printed image is recognized. Original GLBs and tracking files are retained as
runtime fallbacks. Shared character models are hosted by the Galápagos region.

- Original model payload: 38.88 MB.
- Optimized unique model and texture payload: 7.26 MB (81.3% reduction).
- Original tracking file: 7.99 MB.
- Losslessly compressed tracking file: 3.95 MB.
- Khronos glTF Validator: zero errors in 9 original and optimized pairs.

The models were already Draco-compressed. Optimized variants retain the source
geometry bytes and share content-addressed external textures. Opaque base-color
textures use full-resolution, high-quality JPEG only when the measured PSNR
is at least 42 dB and file size falls. Other textures retain their original PNG.
No source file contains an embedded animation clip.

Browser fallback, model-cache eviction and retries were tested with synthetic
events. Physical-book acceptance testing and representative iOS/Android
performance measurements remain necessary before production deployment.

Per-model sizes and texture measurements are in
[asset-report.json](optimized-v1/asset-report.json).

A local headless Chrome run with a synthetic camera frame from the compiled
tracking data successfully recognized target 3 (iguana1) and rendered its
optimized model. Observed tracking readiness was 1.91 s and
recognition-to-model display was 0.30 s. These desktop measurements
were collected locally and are not representative mobile benchmarks.
