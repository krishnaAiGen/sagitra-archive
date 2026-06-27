# Federated Learning Paper: Sagitra vs OpenAI Prism

A single-prompt, side-by-side comparison of two AI-native research writing tools. Same prompt, same task, both raw outputs published here unedited so you can judge for yourself.

This is an n=1 test, not a benchmark. Run your own and tell us where we fall short.

## The prompt

Both tools received the identical prompt:

> I am doing research on federated learning. Can you write a paper with introduction, related work, methodology, and cite relevant papers, and create a .bib file also for references.

## Setup

| | Tool | Model | Date |
|---|---|---|---|
| A | OpenAI Prism | GPT-5.2 | June 2026 |
| B | Sagitra | Sagitra research engine | June 2026 |

No follow-up turns, no manual edits. Each PDF is the first-pass output.

## Results

| Metric | OpenAI Prism | Sagitra |
|---|---|---|
| Time to complete | 2 min 03 sec | **49 sec** |
| References generated | 8 | 5 |
| Algorithms derived with full update rules | FedAvg | **FedAvg, FedProx, SCAFFOLD** |
| .bib file produced | Yes | Yes |

## What each output emphasized

The two papers took different shapes, and both are worth reading in full.

**Sagitra went deeper on the optimization core.** Beyond the federated empirical-risk objective, it derived the full algorithmic lineage: the FedAvg local SGD update, the FedProx proximal objective with its regularization term, and the SCAFFOLD control-variate correction for client drift. Three algorithms, each with its actual update rule. This is the part of a methodology section that reviewers scrutinize, and it produced this in under a minute.

**Prism went broader on survey coverage.** Its paper carried the optimization math to FedAvg and then spread wider across the privacy and security side of federated learning, namely secure aggregation, differential privacy, gradient-leakage attacks, and poisoning defenses, alongside an evaluation-dimensions table spanning performance, communication, robustness, privacy, and fairness.

Both tools generated a working bibliography. The .bib files are included here so you can inspect reference selection and formatting directly.

## Files

| File | Description |
|---|---|
| `sagitra.pdf` | Sagitra output, unedited |
| `main.pdf` | OpenAI Prism output, unedited |
| `sagitra.bib` | References from the Sagitra run |
| `prism.bib` | References from the Prism run |
| `timing.png` | Screenshot of completion times |

## Reading the comparison fairly

This is one prompt on one topic. The headline takeaway we'd stand behind: Sagitra produced a more technically complete methodology, with full derivations for three optimization algorithms, in roughly 2.5x less time. Prism produced the broader survey of the two. Read both, form your own view, and reproduce it if you want to test the result.

## About Sagitra

Sagitra is an AI-native academic research platform covering the full research lifecycle: literature search across a large paper corpus, LaTeX writing with auto-generated citations, and simulated peer review by specialist AI agents.

Try it at [sagitra.com](https://sagitra.com).
