## 📌 Context

This project was carried out during the first year of the engineering program at Polytech Nice Sophia Antipolis, as part of our studies.

We worked as a **group of three students**, with the goal of studying how JPEG compression works and building an implementation of it in Python.

The goal was not to reproduce the full JPEG standard, but to understand and implement several of the mathematical and algorithmic steps that are essential to compressing an image.

## 🎯 Goals

The project allowed us to work on several topics:

* image manipulation;
* matrix processing with NumPy;
* transforming an image into the frequency domain;
* lossy compression;
* matrix manipulation;
* image reconstruction;
* automated testing.

The main idea is to show how an image can be represented differently to reduce the amount of information needed to store it, while keeping an acceptable visual quality.

## 🖼️ General principle

The simplified process used in our project can be represented as follows:

```text
Original image
      ↓
Split into 8 × 8 blocks
      ↓
DCT
      ↓
Quantization
      ↓
Removal / reduction
of high frequencies
      ↓
Compressed data
      ↓
Decompression
      ↓
Reconstructed image
```

## 🔢 Why 8 × 8 blocks?

The image is processed in blocks of **8 × 8 pixels**.

This size makes it possible to work on small portions of the image and to apply to them the mathematical transformations needed for compression.

Each block is processed independently before being put back together.

## 📐 The DCT

The **Discrete Cosine Transform (DCT)** turns the pixel values of a block into coefficients that represent different frequencies.

Low frequencies mainly represent the overall variations of the image, while high frequencies correspond more to details and fast variations.

This representation is particularly useful for compression, because some high-frequency components can be strongly reduced without causing too much visible degradation.

## 🎚️ Quantization

After the DCT, the coefficients are quantized with a quantization matrix.

This step reduces the precision of some coefficients, especially those corresponding to high frequencies.

It is one of the steps responsible for the **lossy** nature of JPEG compression.

The stronger the quantization, the more the data size can be reduced, but the more the quality of the reconstructed image can decrease.

## ⚙️ Next step: the C++ version

At the start of MAM4, the C++ programming project gave us the opportunity to take this work to another language, together with Karim Zrig.

The goal was to rewrite the whole project in **C++20**, without NumPy or SciPy, applying the concepts seen in class: classes and invariants, RAII, the rule of zero, virtual interfaces and separate compilation.

The C++ version produces the same coefficients as the Python version and runs about **11 times faster**. It also adds, as options, the analyses of the report: quality factor, other quantization matrices, triangular truncation and salt-and-pepper noise.

It is described in detail on the [C++ version](C++-Version) page.

## 📚 Technologies used

### Python

Python is the language of the first version of the project.

### NumPy and SciPy

NumPy is used for matrix computations and for the numerical operations needed to implement the DCT and the compression. SciPy provides the CSR sparse matrix format.

### Streamlit

Streamlit provides an interactive web app to compress an image and view the result.

### C++20

C++ is the language of the second version. Matrix computations and the CSR format are written by hand, and images are read with the **stb_image** library.

### Pytest

Pytest automatically checks that the different parts of the Python program work. The C++ version has its own unit tests.

### GitHub

GitHub was used for version control and collaboration on the project.

The repository was then extended with continuous integration, automation and security tools.
