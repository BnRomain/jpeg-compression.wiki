# JPEG Compression

Welcome to the wiki of the **JPEG Compression** project.

This project was carried out by a group of **three students** during our first year of the engineering program at Polytech Nice Sophia Antipolis, which corresponds to the third year of higher education (**Bachelor's level**).

The goal of the project was to study and implement the main mechanisms used in **JPEG image compression**, by developing our own program in Python.

In September 2026, the project was rewritten in **C++20** for the MAM4 C++ programming project, together with Karim Zrig. The repository therefore contains two versions of the same algorithm:

| Version | Folder | Context |
|---|---|---|
| Python (Streamlit app) | `python/` | MAM3 project, group of three |
| C++20 (command line) | `cpp/` | MAM4 C++ project, pair project |

## 🎯 Goal

The project compresses and then decompresses an image by reproducing several fundamental steps of how JPEG works.

The program implements in particular:

* splitting the image into blocks;
* the discrete cosine transform (**DCT**);
* quantization;
* the removal of some high frequencies;
* storing the coefficients in the **CSR** sparse format;
* rebuilding the image;
* decompression.

## 🛠️ Technologies

Python version:

* **Python**
* **NumPy** and **SciPy** (CSR matrices)
* **OpenCV** and **Streamlit**
* **Pytest** and **Ruff**

C++ version:

* **C++20**, **g++** and **make**
* **stb_image** to read and write images

For the whole repository:

* **Git / GitHub**
* **GitHub Actions**, **Dependabot** and **CodeQL**

## 📖 Wiki pages

* **[Project overview](Project-Overview)**: context, goals and technologies.
* **[How it works](How-It-Works)**: the steps of the compression explained.
* **[C++ version](C++-Version)**: architecture, C++ concepts used and results.
* **[Installation and usage](Installation-and-Usage)**: installing and running both versions.
* **[Testing](Testing)**: the automated tests.
* **[CI/CD & automation](CI-CD-and-Automation)**: GitHub Actions, Dependabot, CodeQL, security and community standards.

## 👥 Team

The initial project was carried out by a group of three as part of our studies.

After the project, I kept developing it on GitHub to discover and practice features related to automation, CI/CD and software security.

This last part is a **first personal experience** in this field, carried out as part of my studies and my preparation for the **GitHub Foundations** certification.

The C++ version was then developed with Karim Zrig for the MAM4 C++ programming project.

## 🤝 Contributing

Contributions are welcome: see the [contributing guide](https://github.com/BnRomain/jpeg-compression/blob/main/CONTRIBUTING.md). The project is released under the [MIT License](https://github.com/BnRomain/jpeg-compression/blob/main/LICENSE).
