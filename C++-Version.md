## 📌 Context

The C++ version was developed in September 2026 for the MAM4 C++ programming project, together with Karim Zrig.

The goal: rewrite in **C++20** everything the Python version does (compression module and Streamlit app), without any computation library, applying the concepts of the course.

The result is a command-line program, `jpeg_csr`, in the `cpp/` folder of the repository.

## ▶️ Usage

```bash
cd cpp
make                                                   # builds ./jpeg_csr
./jpeg_csr compress images/astronaut.png --alpha 5     # compression + metrics
./jpeg_csr decompress results/astronaut.csr decoded.png
```

| Option | Purpose | Default |
|---|---|---|
| `--table standard\|uniform\|low\|high` | quantization matrix | `standard` |
| `--alpha A` | quality factor | `1` |
| `--threshold S` | threshold | `2` |
| `--mask square\|triangle` | square or triangular truncation | `square` |
| `--cutoff F` | cutoff frequency | `6` |
| `--noise P` | salt-and-pepper noise added before compression | `0` |
| `--out DIR` | output directory | `results` |

The defaults are those of the Python app. The program writes a `.csr` file (the three sparse matrices, the equivalent of the `.npz` file) and the reconstructed image, then prints the same metrics as Streamlit: retention rate, error, dense size, CSR size, gain and computation time.

## 🧱 Architecture

Each module has a commented header in `cpp/include/` and its implementation in `cpp/src/`.

```text
image file ──load_image──▶ Image ──▶ compress ──▶ CompressedImage ──▶ decompress ──▶ Image ──save_png──▶ PNG
                                        ▲    ▲           │
                       QuantizationTable    FrequencyMask   save_compressed / load_compressed
                                                         ▼
                                                   .csr file
```

| Module | Purpose |
|---|---|
| `Image` | RGB image, cropping to multiples of 8 |
| `Matrix8`, `Dct` | 8 × 8 block, matrix `P` computed only once |
| `QuantizationTable` | quantization matrix and α factor |
| `FrequencyMask` | interface of the `SquareMask` and `TriangleMask` truncations |
| `SparseMatrix` | hand-written CSR format |
| `CompressedImage` | three CSR matrices and the Q matrix, reading and writing of the `.csr` file |
| `image_io` | reading and writing images with stb |
| `codec` | `compress` and `decompress` functions |
| `metrics`, `noise` | L2 error, PSNR, salt-and-pepper noise |

## 🎓 Course concepts in practice

| Concept | Where it appears |
|---|---|
| `const T&` and `T&` | `compress(const Image&, ...)` reads, `add_salt_and_pepper(Image&, ...)` modifies |
| Invariant and `private` | each class checks its invariant in its constructor and throws an exception otherwise |
| RAII | `StbPixels` frees the array allocated by stb, `std::ofstream` closes the file |
| Deleted copy | `StbPixels(const StbPixels&) = delete` |
| Rule of zero | `std::vector` and `std::array` everywhere: no destructor to write |
| Move semantics | `SparseMatrix` constructor: parameters by value, then `std::move` |
| Overloading | `Matrix8::operator()`, `operator*`, `read` and `write` functions |
| Abstract interface | `FrequencyMask` with `virtual`, `override` and a virtual destructor |
| Separate compilation | `include/`, `src/`, `Makefile` |

An example of a useful invariant: the quantization matrix requires divisors ≥ 1. Since the DCT coefficients stay below 1024 in absolute value, this guarantees that each quantized coefficient fits in a 16-bit integer, the type stored in the CSR matrix.

## 📊 Results

`astronaut.png` image (512 × 512), settings of the Python version:

| Setting | Coefficients kept | L2 error | CSR size | Dense / CSR gain |
|---|---|---|---|---|
| α = 1 | 5.79 % | 5.43 % | 273 KiB | 22.5 |
| α = 5 | 2.15 % | 11.29 % | 105 KiB | 58.5 |
| α = 20 | 0.64 % | 32.95 % | 35 KiB | 174 |

With 5 % salt-and-pepper noise, the error relative to the noise-free image drops from 24.0 % (noisy image) to 11.3 % after compression with a triangular truncation: the compression acts as a low-pass filter.

## ⚡ Comparison with the Python version

The `cpp/scripts/compare_with_python.py` script compresses the same image with both versions:

* 786,407 of the 786,432 coefficients are identical;
* the other 25 differ by 1, because of a floating-point rounding on the Python side (the image goes through /255 then ×255, and `D/Q` is for instance 23.999999999999996 instead of 24);
* compression and decompression take **50 ms in C++ versus 543 ms in Python**, about 11 times faster.

## 🔐 Security

* Only the PNG, JPEG and BMP decoders of stb are compiled.
* Images are limited to 16384 pixels per side, which prevents any overflow in the size computations of stb.
* The stb copies were fixed after the CodeQL alerts (see [CI/CD & automation](CI-CD-and-Automation)).
* A `.csr` file is fully validated before being decompressed.

## 📄 Documents

* [Summary report (2 pages, French)](https://github.com/BnRomain/jpeg-compression/blob/main/cpp/docs/report-fr.pdf)
* [Slides (French)](https://github.com/BnRomain/jpeg-compression/blob/main/cpp/docs/slides-fr.pdf)
* [README of the C++ version](https://github.com/BnRomain/jpeg-compression/blob/main/cpp/README.md)
