# Secure Ownership Management and Transfer of Consumer IoT Devices using Self-sovereign Identity

Artifacts for the paper published in **ACM Distributed Ledger Technologies: Research and Practice** (2026).

- **Paper (DOI):** https://doi.org/10.1145/3863945
- **Preprint (arXiv):** https://arxiv.org/abs/2408.17184

**Authors:** Nazmus Sakib, Md Yeasin Ali, Nuran Mubashshira Momo, Marzia Islam Mumu, Masum Al Nahid, Fairuz Rahaman Chowdhury, Md Sadek Ferdous

## What is in this repository

| Folder | Contents |
|---|---|
| `Proverif Scripts/` | Formal models of the four protocols in the paper, written for [ProVerif](https://bblanche.gitlabpages.inria.fr/proverif/) |
| `Raw Performance Data/` | Raw mobile-wallet performance measurements (CPU, memory, energy) used in the evaluation |

### ProVerif scripts

| File | Protocol |
|---|---|
| `exchange_TID_PIN.pv` | Exchange of the device TID and PIN |
| `buying_product.pv` | Buying a product |
| `claiming_ownership.pv` | Claiming ownership of a device |
| `transfering_ownership.pv` | Transferring ownership to a new owner |

All secrecy and authenticity queries in these models return `true`.

## How to run the proofs

1. Install ProVerif (for example `opam install proverif`).
2. Run a script:

```bash
proverif "Proverif Scripts/transfering_ownership.pv"
```

## Citation

```bibtex
@article{sakib2026ssi_iot,
  title   = {Secure Ownership Management and Transfer of Consumer Internet of Things Devices using Self-sovereign Identity},
  author  = {Sakib, Nazmus and Ali, Md Yeasin and Momo, Nuran Mubashshira and Mumu, Marzia Islam and Nahid, Masum Al and Chowdhury, Fairuz Rahaman and Ferdous, Md Sadek},
  journal = {Distributed Ledger Technologies: Research and Practice},
  publisher = {ACM},
  year    = {2026},
  doi     = {10.1145/3863945}
}
```
