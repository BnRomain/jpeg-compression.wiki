This page gives a simplified overview of the steps used by our implementation of JPEG compression. The Python and C++ versions follow exactly the same steps.

## 1. Preparing the image

Before the compression starts, the image is prepared so that it can be processed in blocks of **8 × 8 pixels**.

If the image dimensions are not multiples of 8, the image is cropped so that every block can be processed correctly.

The pixel intensities are then centered: 128 is subtracted so that the values lie between -128 and 127.

## 2. Splitting into blocks

The image is then divided into blocks of size 8 × 8.

```text
┌────────┬────────┬────────┐
│ 8 × 8  │ 8 × 8  │ 8 × 8  │
├────────┼────────┼────────┤
│ 8 × 8  │ 8 × 8  │ 8 × 8  │
├────────┼────────┼────────┤
│ 8 × 8  │ 8 × 8  │ 8 × 8  │
└────────┴────────┴────────┘
```

Each block is then processed independently, for each of the three color channels (red, green, blue).

## 3. DCT

The DCT turns each block of pixels into a matrix of coefficients.

We thus go from a spatial representation:

```text
Pixel values
```

to a frequency-based representation:

```text
Frequency coefficients
```

Mathematically, this is an orthonormal change of basis: `D = P M Pᵀ`, where `P` is the DCT matrix. Since `P` is orthogonal, the inverse transform is simply `M = Pᵀ D P`.

The coefficients located in the different areas of the matrix represent different frequencies.

Low frequencies usually hold a large part of the important visual information.

## 4. Quantization

The coefficients obtained after the DCT are divided by the matching values of a quantization matrix.

A truncation then reduces the precision of the coefficients.

This step reduces the amount of information needed to represent the image.

The matrix can be multiplied by a **quality factor α**: the larger α, the stronger the compression.

## 5. Reducing high frequencies

High frequencies mainly represent fine details and fast variations.

Part of these coefficients can be reduced or removed during compression:

* a **threshold** sets the coefficients that are too small to zero;
* a **truncation** removes the coefficients beyond a cutoff frequency F: square truncation (rows and columns ≥ F, Python version) or triangular truncation (k + l ≥ F, from the project assignment, available in C++).

This reduces the amount of data, at the cost of a loss of information.

This loss explains why a heavily compressed image can show artifacts or lose some details.

## 6. Reconstruction

To decompress, the operations are performed in reverse order.

The quantized coefficients are multiplied by the quantization matrix, then the inverse transform is applied to go back to a spatial representation of the image.

The result is a reconstructed image that is usually different from the original one.

This difference is expected, since the compression is **lossy**.

## 7. Data conversion

The project also uses a **CSR (Compressed Sparse Row)** representation to store the coefficients.

This representation efficiently stores matrices that contain many zeros: only the non-zero values are kept, with their column index and an array that tells where each row starts.

It is particularly useful after some frequency components have been removed. On a 512 × 512 image, fewer than 6 % of the coefficients remain non-zero with the default settings.

## 🧩 Mapping to the code

| Step | Python (`python/jpeg_compression.py`) | C++ (`cpp/`) |
|---|---|---|
| Preparation | `init` | `Image::cropped_to_blocks` |
| DCT | `DCT2_P`, `D_matrix` | `Dct` class |
| Quantization, threshold, truncation | `compression` | `compress`, `QuantizationTable`, `FrequencyMask` |
| CSR storage | `scipy.sparse.csr_matrix` | `SparseMatrix` class |
| Reconstruction | `decompression` | `decompress` |

## 🔄 Overview

The overall process can be summarized as follows:

```text
              COMPRESSION

Image
  │
  ▼
8 × 8 blocks
  │
  ▼
DCT
  │
  ▼
Quantization
  │
  ▼
Coefficient reduction
  │
  ▼
Compressed data (CSR)


              DECOMPRESSION

Compressed data (CSR)
  │
  ▼
Coefficient reconstruction
  │
  ▼
Inverse DCT
  │
  ▼
Reconstructed blocks
  │
  ▼
Reconstructed image
```

## ⚠️ Limitations

Our project is a **simplified educational implementation** of how JPEG works.

It does not try to reproduce the whole industrial JPEG standard (zigzag scan, Huffman coding, YCbCr color space) and is therefore not a complete JPEG encoder.

The main goal was to understand the mathematical and algorithmic principles that make lossy compression possible.
