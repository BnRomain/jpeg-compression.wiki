## 📋 Requirements

For the Python version:

* Python 3.12;
* pip;
* Git.

For the C++ version:

* a C++20 `g++` compiler (GCC 10 or newer);
* `make`.

On Windows, [MSYS2](https://www.msys2.org/) provides `g++` and `mingw32-make` (to use instead of `make`).

## 📥 Getting the repository

```bash
git clone https://github.com/BnRomain/jpeg-compression.git
cd jpeg-compression
```

## 🐍 Python version

### Installing the dependencies

The dependencies are listed, with pinned versions, in `python/requirements.txt`.

Working in a virtual environment is recommended:

```bash
cd python
python -m venv .venv
```

Then activate the virtual environment.

Windows:

```bash
.venv\Scripts\activate
```

Linux / macOS:

```bash
source .venv/bin/activate
```

And install the dependencies:

```bash
pip install -r requirements.txt
```

### Running the app

The Streamlit app starts with:

```bash
streamlit run app.py
```

It opens in the browser. A demo is also available online: [jpeg-csr-compression.streamlit.app](https://jpeg-csr-compression.streamlit.app/).

### Running the tests and the linter

```bash
pip install -r requirements-dev.txt
python -m pytest -v
```

The tests print a coverage report. The Python code is linted and formatted with Ruff, from the repository root:

```bash
ruff check python cpp/scripts
ruff format python cpp/scripts
```

## ⚙️ C++ version

### Building

```bash
cd cpp
make          # builds the ./jpeg_csr program
make test     # runs the unit tests
make demo     # compresses the sample image with several settings
```

### Usage

```bash
./jpeg_csr compress images/astronaut.png --alpha 5 --out results/alpha5
./jpeg_csr decompress results/alpha5/astronaut.csr results/decoded.png
./jpeg_csr help
```

The list of options and the architecture of the program are described on the [C++ version](C++-Version) page.

## 📁 Project structure

```text
jpeg-compression/
│
├── python/
│   ├── app.py
│   ├── jpeg_compression.py
│   ├── requirements.txt
│   ├── requirements-dev.txt
│   ├── tests/
│   │   ├── test_compression.py
│   │   └── test_app.py
│   └── docs/
│       ├── report-fr.pdf
│       └── slides-fr.pdf
│
├── cpp/
│   ├── Makefile
│   ├── include/
│   ├── src/
│   ├── tests/
│   ├── scripts/
│   ├── images/
│   ├── third_party/
│   └── docs/
│
├── .github/
│   ├── CODEOWNERS
│   ├── dependabot.yml
│   ├── pull_request_template.md
│   ├── ISSUE_TEMPLATE/
│   └── workflows/
│       ├── tests.yml
│       ├── cpp-tests.yml
│       ├── dependency-review.yml
│       └── dependabot-automerge.yml
│
├── .editorconfig
├── .gitignore
├── CITATION.cff
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── README.md
├── SECURITY.md
└── ruff.toml
```

The main files are:

| File | Purpose |
| --- | --- |
| `python/app.py` | Streamlit app |
| `python/jpeg_compression.py` | Compression and decompression functions in Python |
| `python/tests/` | Pytest tests |
| `python/requirements.txt` | Python dependencies (pinned versions) |
| `cpp/src/main.cpp` | Entry point of the C++ program `jpeg_csr` |
| `cpp/include/`, `cpp/src/` | Modules of the C++ version |
| `cpp/tests/test_main.cpp` | C++ unit tests |
| `.github/workflows/tests.yml` | Automated Python lint and tests |
| `.github/workflows/cpp-tests.yml` | Automated C++ tests |
| `.github/workflows/dependency-review.yml` | Review of the dependencies added by a pull request |
| `.github/workflows/dependabot-automerge.yml` | Automation of the Dependabot updates |
| `CONTRIBUTING.md` | How to contribute to the project |

## ℹ️ Note

Since this project was carried out in an educational context, the main goal is to understand the steps of the compression and how they are implemented, first in Python and then in C++.
