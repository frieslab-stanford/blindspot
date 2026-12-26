<h1 align="center">
  <img src="assets/logo.png" alt="BlindSpot" width="375">
</h1>

<p align="center">
  <a href="https://arxiv.org/abs/2612.40628"><img src="https://img.shields.io/badge/arXiv-2612.40628-b31b1b" alt="arXiv"></a>
  <a href="https://www.python.org/downloads/"><img src="https://img.shields.io/badge/python-3.11%2B-blue" alt="python"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-blue" alt="license"></a>
  <img src="https://img.shields.io/badge/status-coming%20soon-lightgrey" alt="status">
</p>

`BlindSpot` is an automated, open-weight framework for measuring **errors of omission** — important patient history left out of a response — when LLMs answer questions over longitudinal electronic health records (EHRs). It generates synthetic instructions and omission-focused rubrics from real patient EHR timelines, then benchmarks LLMs without requiring a clinician checking every response against the full record.

> [!NOTE]
> **Code coming soon.** This repository accompanies the paper below and is being prepared for release. Watch or star the repo to be notified.

## Paper

**Scalable Benchmarking of Large Language Model Errors of Omission in Longitudinal Electronic Health Records**
Scott Fleming\*, Arjun Beniwal\*, Shreyas Bhave\*, Minh Phan, Nam Le, Carson Lam, Jason Alan Fries
arXiv:[2612.40628](https://arxiv.org/abs/2612.40628), 2026. *(\*equal contribution)*

```bibtex
@article{fleming2026blindspot,
  title   = {Scalable Benchmarking of Large Language Model Errors of Omission in Longitudinal Electronic Health Records},
  author  = {Fleming, Scott and Beniwal, Arjun and Bhave, Shreyas and Phan, Minh and Le, Nam and Lam, Carson and Fries, Jason Alan},
  journal = {arXiv preprint arXiv:2612.40628},
  year    = {2026}
}
```

## License

Apache 2.0 — see [LICENSE](LICENSE).
