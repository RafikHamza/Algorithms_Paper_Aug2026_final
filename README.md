# Algorithms 18(8) 480 — Reproducibility Notebook (Paper‑Matched Implementation)

This repository contains a **paper‑matched reproducibility implementation** in a single Jupyter notebook:

- `algorithms_18_480_repro_final.ipynb`

It follows the architecture described in the paper (PQC KEM + HKDF + AES‑GCM channel + CKKS SIMD image ops) and reproduces the **tables/figures workflow** with repeated runs.

> Note: exact timing numbers will vary across machines (CPU, OS, Python, library builds). The goal is to reproduce the **design** and **trends**, not identical milliseconds and remember to smile.

---

## Reference Paper

MDPI Algorithms, Volume 18, Issue 8, Article 480.

Please cite the paper when using ideas, algorithms, or experimental methodology.


@Article{a18080480,
AUTHOR = {Hamza, Rafik},
TITLE = {A Quantum-Resistant FHE Framework for Privacy-Preserving Image Processing in the Cloud},
JOURNAL = {Algorithms},
VOLUME = {18},
YEAR = {2025},
NUMBER = {8},
ARTICLE-NUMBER = {480},
URL = {https://www.mdpi.com/1999-4893/18/8/480},
ISSN = {1999-4893},
DOI = {10.3390/a18080480}
}


APA Style
Hamza, R. (2025). A Quantum-Resistant FHE Framework for Privacy-Preserving Image Processing in the Cloud. Algorithms, 18(8), 480. https://doi.org/10.3390/a18080480
---

## What this notebook implements

- **PQC KEM**: ML‑KEM‑512 / Kyber‑512 backend (auto‑detected; self‑tested)
- **Session key derivation**: HKDF
- **Authenticated channel**: AES‑256‑GCM
- **FHE**: CKKS with paper‑matched parameters:
  - `poly_modulus_degree = 8192`
  - modulus chain `[31, 26, 26, 26]`
  - global scale `2**26`
- **SIMD image ops**:
  - brightness adjustment
  - watermark embedding (with strict size check)

---

## Input images used

By default the notebook uses **synthetic grayscale images** (seeded random values in `[0,1)`).  
You can replace this with any real image (grayscale), but note the packing limit:

- CKKS slots = `poly_modulus_degree / 2 = 4096`
- So the packed image must satisfy: `H * W <= 4096`  
  Example: `64×64` fits; `224×224` does not.

---

## Outputs (results, tables, figures)

After running the notebook, it writes results to a folder:

- `outputs_algorithms_18_480/`

Typical outputs:

- `table1_*.csv`, `table2_*.csv`, `table3_*.csv`
- `figure1_*.png`, `figure2_*.png`, `figure3_*.png`

---

## Quick start

### 1) Create an environment

**Recommended**: Python 3.10 or 3.11 (TenSEAL may fail to install on some systems with Python 3.12).

Example (venv):

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -U pip setuptools wheel
```

### 2) Install dependencies

Minimal:

```bash
python -m pip install numpy pandas matplotlib pillow tqdm cryptography pqcrypto
```

FHE (TenSEAL):

```bash
python -m pip install tenseal
```

If `pip install tenseal` fails on your machine, you may need build tools (compiler, cmake, etc.) or a prebuilt environment (Docker/Colab). In that case, the notebook will print a clear message and skip FHE sections.

### 3) Run the notebook

Open Jupyter and run all cells:

```bash
python -m pip install notebook
jupyter notebook
```

Then open `algorithms_18_480_repro_final.ipynb` and choose **Run All**.

---

## Heavy experiments (Figure 3)

Figure 3 evaluates multiple `poly_modulus_degree` values and is computationally heavy.

In the notebook:
- `RUN_HEAVY_EXPERIMENTS = True` enables it
- `DEFAULT_RUNS = 100` repeats each measurement 100 times

If it is too slow on your machine, set:
- `RUN_HEAVY_EXPERIMENTS = False`  
or reduce:
- `DEFAULT_RUNS = 20`

---

## Known limitations 

1) **Noise budget monitoring**: the paper refers to checking `NOISEBUDGET()` as part of theory part to check the noise budget. Herein, tenSEAL does not always expose SEAL’s invariant noise budget in Python.  
   The notebook uses a best‑effort probe when available, otherwise a proxy check based on CKKS level/rescale usage.

2) **Rotation keys / 2D convolution**:  the paper mentions rotations enable *future* 2D convolutions. The notebook includes rotation keys and a small demo; it is not a full production convolution pipeline.

3) **Exact timing match**: results depend on CPU, OS, Python version, and library build options. This is normal for reproducibility artifacts.

---

## License

This repository contains an independent implementation for reproducibility.  


---

## Suggested citation (software)

@Article{a18080480,
AUTHOR = {Hamza, Rafik},
TITLE = {A Quantum-Resistant FHE Framework for Privacy-Preserving Image Processing in the Cloud},
JOURNAL = {Algorithms},
VOLUME = {18},
YEAR = {2025},
NUMBER = {8},
ARTICLE-NUMBER = {480},
URL = {https://www.mdpi.com/1999-4893/18/8/480},
ISSN = {1999-4893},
DOI = {10.3390/a18080480}
}




---

## Contact

Notebook author: Prof. Rafik HAMZA ; Tokyo International University (TIU), Japan
Email: IDK I forget it. Contact me and I will give you my email.
