## 🎯 Why test the project?

Image compression relies on several mathematical and matrix operations.

A mistake in one of these operations can affect the whole process.

We therefore set up automated tests to check the different parts of the program.

The tests make sure that the functions produce consistent results and that the compression and decompression steps work together.

## 🐍 Tests of the Python version

The Python version uses **Pytest**. The tests are in `python/tests/`:

| Test | What it checks |
| --- | --- |
| `test_dct_matrix_shape` | the dimensions of the DCT matrix |
| `test_dct_matrix_is_orthogonal` | the orthogonality of the DCT matrix |
| `test_init_crops_image_to_multiple_of_8` | the adjustment of the image dimensions |
| `test_d_matrix` | the construction of the matrix D |
| `test_compression` | the compression |
| `test_compression_removes_high_frequencies` | the removal of high frequencies |
| `test_decompression` | the decompression |
| `test_compression_decompression_pipeline` | the complete pipeline |
| `test_csr_conversion` | the CSR conversion |
| `test_app_starts_without_error` | that the Streamlit app starts without error |
| `test_app_default_threshold_matches_compression_module` | the default threshold of the app |

The last two tests (`test_app.py`) use the testing tool built into Streamlit, which runs the app without a browser.

Local run:

```bash
cd python
pip install -r requirements-dev.txt
python -m pytest -v
```

The expected result looks like:

```text
11 passed
```

Before the tests, the code is checked with **Ruff** from the repository root:

* `ruff check python cpp/scripts` detects errors such as unused imports or undefined names;
* `ruff format --check python cpp/scripts` checks that the code follows a consistent, Black-compatible formatting style.

Each test run also measures the **coverage** of the code with `pytest-cov` (configuration in `python/pyproject.toml`). `jpeg_compression.py` is fully covered; the upload part of `app.py` is not, because the Streamlit testing tool cannot simulate a file upload. The CI fails if the total coverage drops below 60 %.

## ⚙️ Tests of the C++ version

The C++ version has 17 test functions, written with `assert` in `cpp/tests/test_main.cpp`. They mirror the Python tests and also check:

* the invariant of each class (image dimensions, divisors of the quantization matrix, structure of the CSR matrices, cutoff frequencies);
* the image size limit;
* writing then reading back a `.csr` file;
* the salt-and-pepper noise and the quality metrics;
* the parsing of the command-line options.

Local run:

```bash
cd cpp
make test
```

Expected result:

```text
All tests passed (17 test functions).
```

On Linux and macOS, `make test SANITIZE=1` runs the tests with **AddressSanitizer** and **UndefinedBehaviorSanitizer**, which detect memory errors and undefined behavior.

## 🔁 Comparing both versions

The `cpp/scripts/compare_with_python.py` script compresses the same image with both versions and compares the resulting coefficients:

```bash
cd cpp
make
python scripts/compare_with_python.py images/astronaut.png
```

On a 512 × 512 image, 786,407 of the 786,432 coefficients are identical; the other 25 differ by 1 because of a floating-point rounding on the Python side.

## 🔄 Automated tests with GitHub Actions

The tests do not only run on our machines.

**GitHub Actions** pipelines run them automatically on every pull request and every push to `main`:

* **Python tests**: installation of the dependencies, Ruff lint and format check, then `pytest` with coverage;
* **C++ tests**: `make test` under sanitizers, `make demo`, then line coverage with gcovr (the CI fails below 80 %).

The coverage reports of both versions are published in the summary of each workflow run.

This makes sure that a change does not introduce a regression.

The principle is:

```text
Code change
        ↓
  Pull Request
        ↓
 GitHub Actions
    ↙       ↘
 Pytest    make test
    ↘       ↙
   Tests OK?
    ↙      ↘
  Yes       No
    ↓        ↓
 Accepted   Error
```

This automation was then completed by other quality, security and dependency management tools.

They are described on the [CI/CD & automation](CI-CD-and-Automation) page.
