## 🚀 A first personal experience

After the group project, I wanted to keep developing it, using the GitHub repository as a way to discover practices related to **CI/CD, automation and software security**.

This part is a **first personal experience in setting up a CI/CD pipeline**.

I did not really know all these tools yet, nor how to integrate them into a real project. I therefore relied on my studies, the GitHub documentation and AI as a learning and support tool.

The goal was to gradually understand how these tools work, then to put them into practice directly on the project.

The arrival of the C++ version (September 2026) was an opportunity to extend this pipeline to a second language.

---

## 🔄 Continuous integration with GitHub Actions

The first step was to set up a continuous integration pipeline with **GitHub Actions**.

On every `push` to `main` and on every **pull request**, several workflows run:

| Workflow | File | Purpose |
| --- | --- | --- |
| Python tests | `tests.yml` | installs Python and the dependencies, checks linting and formatting with Ruff, then runs `pytest` (11 tests) with a coverage report |
| C++ tests | `cpp-tests.yml` | builds and runs the C++ tests under sanitizers, runs `make demo`, then measures line coverage with gcovr |
| Dependency review | `dependency-review.yml` | blocks a pull request that adds a vulnerable dependency |
| CodeQL | GitHub default setup | security analysis of the Python code, the C++ code and the workflows |

```text
      Push / Pull Request
               ↓
         GitHub Actions
     ↙        ↓        ↘
  Pytest   make test   Dependency review
     ↘        ↓        ↙
            CodeQL
               ↓
            ✅ / ❌
```

This automatically checks that the changes made to the project have not broken it.

---

## 🤖 Dependabot

I then discovered and configured **Dependabot** to automate the monitoring of the project's dependencies.

Two categories are monitored:

* the Python dependencies of `python/requirements.txt` and `python/requirements-dev.txt`;
* the GitHub Actions used in the workflows.

The versions of the Python dependencies are **pinned** (for example `numpy==2.5.3`). This is what lets Dependabot know which version is used, propose updates and flag vulnerable versions.

The C++ version only uses one library, **stb**, copied into `cpp/third_party/`. Dependabot cannot track this kind of file: stb updates are checked manually, following the procedure described in `cpp/third_party/README.md`.

Dependabot checks for new versions every week and can create pull requests automatically.

### Grouping updates

I configured Dependabot to group **patch** and **minor** updates.

This avoids having many separate pull requests when several small updates are available.

**Major** updates are kept separate, so that one that breaks the tests stays open on its own without holding back the others.

---

## ⚡ Auto-merge

To go further with automation, I set up a GitHub Actions workflow that automatically enables auto-merge for every Dependabot pull request.

It works as follows:

```text
Dependabot detects an update
              ↓
        Pull Request
              ↓
   dependabot-automerge workflow
              ↓
      Auto-merge enabled
   (patch, minor and major)
              ↓
       Required checks
        ↙           ↘
     Pass           Fail
       ↓              ↓
 Automatic merge   Stays open
```

Auto-merge does not merge immediately: GitHub waits until the **required checks** of the `main` branch have passed (see below). Without these rules, the pull request could be merged before the tests finish.

At first, major updates stayed manual: the workflow only added a comment asking for a review. In practice these pull requests piled up and kept sending review requests, so every update now merges once the tests pass, and the files Dependabot updates have no code owner in `CODEOWNERS`, so its pull requests no longer request a review. The required checks remain the safety net: a major update that breaks the tests is never merged.

### Lesson learned: a YAML parsing error

The first version of this workflow ran a command written on a single line, and its text contained `: ` (a colon followed by a space). In YAML, this sequence starts a new key: the file became invalid, the workflow failed on every push and Dependabot could no longer read the GitHub Actions configuration (`dependency_file_not_parseable` error).

The fix (pull request #8) was to write the command as a block scalar (`run: |`). It is a good reminder to validate the YAML syntax of a workflow before pushing it.

---

## 🛡️ Protection of the `main` branch

Protection rules (a **ruleset**) are configured for the main branch.

The goal is to prevent a change from being integrated without going through the planned checks.

The rules include:

* the use of pull requests;
* required checks: `python`, `cpp` and `dependency-review`;
* the branch no longer has to be up to date with `main` before merging: Dependabot only rebases its pull requests on a conflict, so one that was merely behind `main` stayed blocked;
* the branch cannot be deleted and its history cannot be rewritten.

This gives a more reliable validation pipeline before a change is integrated.

---

## 🔐 Code Scanning

I also enabled **Code Scanning** with **CodeQL** to add an automated analysis of the code.

This feature looks for some vulnerabilities and bad practices directly in the source code. It currently analyzes three languages: Python, C/C++ and GitHub Actions workflows.

### First alerts on the C++ code

When the C++ version was added, CodeQL reported **13 high-severity alerts** of the type *Multiplication result converted to larger type*, all in the stb library copied into the repository.

The problem: some buffer sizes were computed as a product of `int` values (for example width × height × 4) before being converted to `size_t`. For a large enough image, the product can exceed the capacity of an `int`: the allocated size becomes wrong, which can lead to a buffer overflow.

The fixes:

* the first two alerts were fixed by pull requests proposed by Copilot (#5 and #6);
* the other eleven were fixed by computing the sizes in `size_t` before the multiplication;
* in addition, as defense in depth, only the PNG, JPEG and BMP decoders are compiled, and images are limited to 16384 pixels per side, which makes the overflow impossible even in the computations that were not flagged;
* a test checks this limit, and all the changes to stb are listed in `cpp/third_party/README.md`.

It complements the other tools:

```text
Dependabot + Dependency review
    ↓
Dependency security

Code Scanning (CodeQL)
    ↓
Code security

GitHub Actions
    ↓
Automated checks

Branch protection
    ↓
Control over integration
```

The goal is not only to check that the program works, but also to gradually improve its quality and security. The vulnerability reporting policy is described in `SECURITY.md`.

---

## 🤝 Community standards

To make the repository easier to understand and to contribute to, it follows the community standards recommended by GitHub:

| File | Purpose |
| --- | --- |
| `README.md` | project presentation, badges and usage |
| `LICENSE` | MIT License |
| `CONTRIBUTING.md` | development setup, coding guidelines and pull request process |
| `CODE_OF_CONDUCT.md` | Contributor Covenant 2.1 |
| `SECURITY.md` | private vulnerability reporting |
| `.github/ISSUE_TEMPLATE/` | forms for bug reports and feature requests |
| `.github/pull_request_template.md` | checklist for every pull request |
| `.github/CODEOWNERS` | automatic review requests, except on the files Dependabot updates |
| `CITATION.cff` | citation metadata ("Cite this repository" button) |
| `.editorconfig`, `ruff.toml` | shared editor and lint settings |

---

## 🏷️ Versioning and releases

The project follows **Semantic Versioning** (`MAJOR.MINOR.PATCH`):

* **MAJOR**: incompatible change (command-line options, `.csr` file format, Python functions);
* **MINOR**: new backward-compatible feature (a new option or quantization table);
* **PATCH**: backward-compatible bug fix.

Each version is published as a **GitHub release** with a `vX.Y.Z` tag. The release notes are generated from the merged pull requests and grouped by label (new features, bug fixes, documentation, dependencies), as configured in `.github/release.yml`. Version `v1.0.0` corresponds to the MAM4 C++ project deliverable, with the report and the slides attached.

---

## 🧩 A learning process

This part of the project matters a lot to me because it is a **first hands-on discovery of CI/CD and DevOps practices**.

I started from a fairly simple student project and gradually tried to understand how to automate tasks that used to be done manually.

I relied on:

* my studies;
* the official GitHub documentation;
* experimenting directly on the repository;
* AI as a learning tool and to help me understand.

AI helped me discover different possibilities, understand the configuration files and set up the workflows. I then tested and checked the different configurations directly on the project.

This experience let me put into practice several concepts I had never implemented before:

* continuous integration;
* GitHub Actions workflows;
* automated dependency management;
* automated pull requests;
* auto-merge;
* branch protection;
* automated code analysis and fixing security alerts;
* first notions of CI/CD and DevOps.

---

## 🎓 Link with my studies

This work was carried out as part of my engineering studies, and in particular my preparation for the **GitHub Foundations certification**.

The goal was not simply to turn on GitHub features, but above all to understand their role and value in a real project.

The initial project, carried out as a group during our first year of the engineering program, thus became for me a **testing ground** to gradually discover modern software development practices.

This experience is a first step in my learning of CI/CD and automation, fields I want to keep exploring.

---

## 📌 Result

The project now has an automated pipeline that makes it possible to:

```text
Develop
    ↓
Open a pull request
    ↓
Automated tests (Python and C++)
    ↓
Code (CodeQL) and dependency analysis
    ↓
GitHub checks
    ↓
Validation
    ↓
Merge
```

And for dependencies:

```text
Dependabot
    ↓
Update detected
    ↓
Pull request
    ↓
Tests
    ↓
Tests pass → Auto-merge (patch, minor and major)
Tests fail → Stays open
```

This evolution gradually turns a simple student project into a repository that uses modern development practices, while being for me a first hands-on experience of putting them into practice.
