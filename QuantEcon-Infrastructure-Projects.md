# Projects

1. [Migration to Jupyter Book: https://python.quantecon.org](https://github.com/QuantEcon/meta/wiki/_new#migration-to-jupyter-book-httpspythonquanteconorg)
2. [Migration to Jupyter Book: https://python-advanced.quantecon.org](https://github.com/QuantEcon/meta/wiki/_new#migration-to-jupyter-book-httpspython-advancedquanteconorg)
3. [Documentation Maintenance](https://github.com/QuantEcon/meta/wiki/_new#project-documentation)

**Risks to Schedule:**

1. Import executable code from files (**Status:** In-Work, **PR:** https://github.com/executablebooks/MyST-NB/pull/286)

   **Mitigation Option:** Incorporate code in `md` files and revert once support is available

2. Bugs that require software updates during the review phase

---
Migration to Jupyter Book: https://python.quantecon.org
---

**Step 1: Initial Deployment as MVP** 

**Timeframe:** 15th January 2021

Deploy to `gh-pages` with the following supported:

1. HTML (publish via GitHub actions)
2. Download Notebook Support (via sphinx-tojupyter)
3. Google Colab Execution Support (via sphinx-tojupyter)
4. PDF support (via browser)

with:
- [ ] fixes for [Shu's lecture comparison project](https://github.com/QuantEcon/lecture-python.myst/issues)
- [ ] a similar [deployment checklist](https://github.com/QuantEcon/lecture-python-programming.myst/issues/43)

**Step 2: Feature Parity with Jupinx**

**Timeframe:** Development of features in February 2021

- [ ] Execution Status / Coverage (**Status:** No Development Work Allocated Yet) but `jupyter-cache` does give execution statistics that can be checked as part of [weekly maintenance tasks](https://github.com/QuantEcon/meta/wiki/Weekly-Maintenance-Tasks-and-Schedule)
- [ ] PDF generation via LaTeX

**Step 3: TBD**

Update lectures to use more jupyter-book features in MyST source files

---
Migration to Jupyter Book: https://python-advanced.quantecon.org
---

**Current Failing Lectures:**

- [ ] amss
- [ ] amss3
- [ ] chang_credible
- [ ] chang_ramsey

**Step 1: Initial Deployment as MVP** 

**Timeframe:** 6th February 2021

Deploy to `gh-pages` with the following supported:

1. HTML (publish via GitHub actions)
2. Download Notebook Support (via sphinx-tojupyter)
3. Google Colab Execution Support (via sphinx-tojupyter)
4. PDF support (via browser)

with:
- [ ] conduct a lecture comparison review (@Shu)
- [ ] a similar [deployment checklist](https://github.com/QuantEcon/lecture-python-programming.myst/issues/43)

**Step 2: Feature Parity with Jupinx**

**Timeframe:** Development of features in February 2021

See `lecture-python` project above for details. Once features are developed they can be deployed to both lecture series.

---
Project: Documentation
---

**Timeline:** Ongoing

* [Half a Day / Week] Updates to

  * https://github.com/quantecon/QuantEcon.manual
  * https://github.com/quantecon/jupinx
  * https://github.com/quantecon/sphinxcontrib-jupyter
  * https://github.com/quantecon/jupyter-book
