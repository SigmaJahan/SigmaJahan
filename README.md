# Sigma Jahan

I lead AI research at [Arken Innovations](https://thearken.com/) and co-founded [ScholarPanel](https://scholarpanel.com). I earned my PhD in Computer Science at Dalhousie University in 2026. My work asks why AI systems fail, how to catch failures that look like correct output, and how to evaluate models so the reported numbers hold up.

## Now

**Head of AI Research, Arken Innovations.** I lead AI research for regulated domains such as maritime and defense. A regulatory claim holds only under scope conditions like vessel class, jurisdiction, regulation revision and effective date, so a correctly cited answer can still be wrong for the case at hand. I design the checks that test whether the evidence applies before the system answers, and the system abstains when that test fails. I also design the evaluation and production monitoring around the trade-off between risk and coverage.

**Co-founder and CEO, [ScholarPanel](https://scholarpanel.com/).** ScholarPanel, a company I co-founded, builds systems to dynamically evaluate human understanding. Our evaluation engine translates an evaluation's goals, criteria, and constraints into an adaptive process that interprets responses, tracks evidence of understanding, and intelligently determines what to explore next. Our evaluation engine separates language-model interpretation from explicit decision logic, allowing the same engine to support different domains and forms of evaluation while preserving their distinct and auditable standards of evidence and judgment. One of our products, [Preparazzi](https://preparazzi.ai/), uses the engine to prepare people for high-stakes assessments such as a thesis defense, a job talk or a faculty interview.

## Research

My research covers software reliability and machine learning, with a focus on detecting, diagnosing and repairing faults in deep neural networks and transformers. The code and data behind each paper are public.

| Project | What it does | Venue |
|---|---|---|
| [DEFault++](https://github.com/SigmaJahan/DEFaultpp-Transformer-Debugging) | Detects and diagnoses faults in transformer models. Its benchmark of 5,556 labeled training runs took 54,850 fine-tuning runs (about 27,000 GPU-hours on A100 and H100) across seven pretrained transformers. | TOSEM (under review) |
| [Attention fault taxonomy](https://github.com/SigmaJahan/attention-fault-taxonomy) | Classifies 555 real faults in attention-based models from 96 projects and 10 frameworks. | ICSE 2026 |
| [ROBIN](https://github.com/SigmaJahan/robin-attention-bias-repair) | Finds the attention heads that carry social bias in language models and removes a small bias subspace at inference. It cut BERT's WinoBias gap from 45.97 to 19.14. | ICSME 2026 |
| [Deep4ge](https://github.com/SigmaJahan/deep4ge) | Dataset of 14,227 training logs from mutated deep learning programs, labeled across 7 fault categories. | ICSME 2026 |
| [Evaluation-strategy gap](https://github.com/SigmaJahan/Evaluation-Strategy-Gap-Study) | Measures how cross-program evaluation changes the reported accuracy of fault-diagnosis models. | ICSME 2026 |
| [DEFault](https://github.com/SigmaJahan/DEFault-DNN-Debugging) | Detects and diagnoses faults in deep neural network programs and explains the root cause with SHAP. Try the [live tool](https://default-ai.com/). | ICSE 2025 |
| [Hessian analysis](https://github.com/SigmaJahan/hessian-attention-fault-diagnosis) | Uses Hessian curvature to find fault-prone components in attention-based models. | FSE 2025 |
| [Bug localization in deep learning](https://github.com/SigmaJahan/deep-learning-bug-localization) | Studies why bug localization is harder in deep learning systems, using 2,365 deep learning bugs and 2,913 traditional software bugs. | EMSE 2025 |
| [Duplicate bug reports](https://github.com/SigmaJahan/duplicate-bug-report-dissimilarity) | Studies how textual dissimilarity affects duplicate bug report detection. | SANER 2023 |
| [IoT botnet detection](https://github.com/SigmaJahan/iot-botnet-detection-ica) | Detects botnet traffic from IoT devices with Independent Component Analysis and a Random Forest classifier, tested on the N-BaIoT and IoT-23 datasets. | JICT 2022 |

The full publication list is on [Google Scholar](https://scholar.google.ca/citations?user=aLJipyEAAAAJ&hl=en).

## Open source

| Project | What it does |
|---|---|
| [DeFacto](https://github.com/SigmaJahan/defacto-eval) | Tests whether an LLM evaluation result is valid. It detects benchmark leakage, measures how reliable an LLM judge or reward model is, flags reward hacking and score drift, and writes audit reports mapped to NIST AI RMF, OSFI E-23 and the EU AI Act. It needs only NumPy. Install it with `pip install defacto-eval`. |

## Tools I use

Python, PyTorch, Hugging Face Transformers, TensorFlow and Keras, scikit-learn, XGBoost, SHAP, LoRA and PEFT, LangChain, LangGraph, LlamaIndex, GraphRAG, Docker, GitHub Actions, AWS, Google Cloud.

## Elsewhere

[Website](https://www.sigmajahan.com) · [Google Scholar](https://scholar.google.ca/citations?user=aLJipyEAAAAJ&hl=en) · [LinkedIn](https://www.linkedin.com/in/sigmajahan/) · [ORCID](https://orcid.org/0000-0002-6024-3018) · [Substack](https://sigmajahan.substack.com/) · [X](https://x.com/JahanSigma)
