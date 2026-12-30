<a href="https://aiexponent.com"><img src="https://raw.githubusercontent.com/aiexponent/.github/main/profile/assets/overview/banner.svg" width="100%" alt="AiExponent · Evidence as code. Open-source tools for the EU AI Act."></a>

**AiExponent** helps engineering teams turn AI tests, risk assessments and license scans into files their reviewers can inspect. Choose a task to see a sample report, or go straight to the code.

| Task and sample report | Repository |
| --- | --- |
| [Screen an AI use case](#litmusai) | [LitmusAI](https://github.com/aiexponent/litmusai) |
| [Assess risk](#riskforge) | [RiskForge](https://github.com/aiexponent/riskforge) |
| [Test retrieval quality](#rag-benchmarking) | [RAG Benchmarking](https://github.com/aiexponent/rag-benchmarking) |
| [Check licenses](#license-compliance-checker) | [License Compliance Checker](https://github.com/aiexponent/license-compliance-checker) |

[Installation guide](https://aiexponent.com/docs/install) · [Document analyser (alpha)](#agentic-document-analyser-alpha) · [Roadmap](https://aiexponent.com/docs/roadmap) · [Contribute](#contribute)

## LitmusAI

**Article 5 · Prohibited practices**<br>
Run `litmus init` to create a questionnaire. Fill in `system.yaml`, then run `litmus screen system.yaml` offline. In this example, LitmusAI flagged a system that infers employees’ emotions during video calls.

<a href="https://aiexponent.com/samples/litmusai/report.json"><img src="https://raw.githubusercontent.com/aiexponent/.github/main/profile/assets/overview/litmusai.svg" width="100%" alt="LitmusAI flagged Article 5(1)(f) red for workplace emotion inference. The other nine categories were clear."></a>

The system, company and named reviewer are fictional. The reference ruleset has had no external legal review.

```sh
pip install litmus-screener
litmus init
```

[Repository](https://github.com/aiexponent/litmusai) · [Quick start](https://aiexponent.com/docs/litmusai) · [Sample JSON](https://aiexponent.com/samples/litmusai/report.json) · [Sample SARIF](https://aiexponent.com/samples/litmusai/report.sarif)

## RiskForge

**Article 9 · Risk management**<br>
Record risks, controls and who made each decision. In this fictional loan scoring project, the team recorded a plan to remove postcodes from the model. Their Risk Management File shows an initial bias score of 12 and an estimated residual score of 6.

<a href="https://aiexponent.com/samples/riskforge/rmf.pdf"><img src="https://raw.githubusercontent.com/aiexponent/.github/main/profile/assets/overview/riskforge.svg" width="100%" alt="Risk scores before and after mitigation. Three of ten scores fell. Missing data audit went from 20 to 6, credit scoring bias from 12 to 6 and missing rights assessment from 12 to 6."></a>

```sh
pip install riskforge
riskforge init --help
```

[Repository](https://github.com/aiexponent/riskforge) · [Quick start](https://aiexponent.com/docs/riskforge) · [Sample PDF](https://aiexponent.com/samples/riskforge/rmf.pdf) · [Sample JSON](https://aiexponent.com/samples/riskforge/rmf.json)

## RAG Benchmarking

**Article 15 · Accuracy**<br>
Compare the documents your retriever returns with the ones you marked relevant. Across ten loan policy questions, the top three results included every relevant document, but only 53% of the returned documents were relevant.

<a href="https://aiexponent.com/samples/rag-benchmarking/retrieval-report.json"><img src="https://raw.githubusercontent.com/aiexponent/.github/main/profile/assets/overview/rag-benchmarking.svg" width="100%" alt="Ten sample questions at k = 3. Precision 0.533, recall 1.000, mean reciprocal rank 0.783 and nDCG 0.844."></a>

```sh
pip install rag-benchmarking
```

[Repository](https://github.com/aiexponent/rag-benchmarking) · [Run the offline Python example](https://aiexponent.com/docs/rag-benchmarking) · [Sample JSON](https://aiexponent.com/samples/rag-benchmarking/retrieval-report.json)

## License Compliance Checker

**Article 53 · Model documentation**<br>
Scan a project for software and model licenses, check them against a policy and export a software bill of materials (SBOM). The sample shows three of the loan scoring project’s eight packages. The command below skips online license lookups. If you set `LCC_OPA_URL`, the policy check still sends scan data to that server. Unset it to skip that request.

<a href="https://aiexponent.com/samples/license-compliance-checker/sbom.cdx.json"><img src="https://raw.githubusercontent.com/aiexponent/.github/main/profile/assets/overview/license-compliance-checker.svg" width="100%" alt="Three of eight packages in the CycloneDX SBOM. FastAPI uses MIT, Uvicorn uses BSD-3-Clause and XGBoost uses Apache-2.0."></a>

```sh
pip install \
  license-compliance-checker
lcc scan . --offline
```

[Repository](https://github.com/aiexponent/license-compliance-checker) · [Quick start](https://aiexponent.com/docs/license-compliance-checker) · [Sample SBOM](https://aiexponent.com/samples/license-compliance-checker/sbom.cdx.json) · [Scan excerpt](https://aiexponent.com/samples/license-compliance-checker/scan-report.excerpt.json)

## Before you use the reports

All four packages are open source under [Apache 2.0](https://github.com/aiexponent/.github/blob/main/LICENSE). LitmusAI and RiskForge run offline. RAG Benchmarking calculates retrieval metrics locally and can send samples to a model for other evaluations. License Compliance Checker uses online lookups by default. Add `--offline` to skip them.

These reports help a qualified reviewer assess your system. They do not establish compliance or replace legal advice or a conformity assessment.

[How we test the tools](https://aiexponent.com/trust) · [EU AI Act timeline](https://aiexponent.com/eu-ai-act#timeline)

## Agentic Document Analyser (alpha)

**Experimental · Use public or synthetic documents only.** This prototype uses a hosted vision model to turn a PDF or image into structured JSON. It has no authentication, so keep production and confidential documents out of it.

<a href="https://github.com/aiexponent/agentic-document-analyser"><img src="https://raw.githubusercontent.com/aiexponent/.github/main/profile/assets/overview/agentic-document-analyser.svg" width="100%" alt="Experimental workflow. A hosted vision model reads a PDF or image and returns structured JSON."></a>

[Repository](https://github.com/aiexponent/agentic-document-analyser) · [Setup and limitations](https://aiexponent.com/docs/agentic-document-analyser)

## Contribute

A useful first contribution can be a screening scenario, a risk question, a retrieval test case or a license policy. [Read the contribution guide](https://github.com/aiexponent/.github/blob/main/CONTRIBUTING.md) or [find a good first issue](https://github.com/search?q=org%3Aaiexponent+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22).

Report vulnerabilities privately to [security@aiexponent.com](mailto:security@aiexponent.com). [Security policy](https://github.com/aiexponent/.github/blob/main/SECURITY.md) · [Code of conduct](https://github.com/aiexponent/.github/blob/main/CODE_OF_CONDUCT.md)

[Website](https://aiexponent.com) · [Documentation](https://aiexponent.com/docs) · [Advisory](https://askajay.ai/?utm_source=github&utm_medium=org_profile&utm_campaign=oss_funnel) · [Contact](mailto:hello@aiexponent.com)
