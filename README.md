# AXIONYX Benchmarks

The canonical evaluation framework for the AXIONYX ecosystem. 

> **Guiding Principle:** A capability is not complete until it can be benchmarked, reproduced, and compared over time.

## Mission

To provide rigorous, reproducible, and transparent evidence of performance for every engine and application within the ecosystem. 

## Vision

AXIONYX Benchmarks separates the *evaluation* of performance from the *implementation* (Engine) and the *assets* (Data). This repository does not store data; instead, it defines explicit manifests detailing **how** an engine should be evaluated against canonical datasets.

## The AXIONYX Ecosystem Architecture

Notice how each repository has a distinct responsibility:
* **axionyx-research** → Why (Theory)
* **axionyx-standards** → Rules (Governance)
* **axionyx-engine** → Architecture (Implementation)
* **axionyx-data** → Knowledge Assets (Evidence)
* **axionyx-benchmarks** → Evidence of Performance (Evaluation)

## Canonical Structure

```text
axionyx-benchmarks/
├── benchmarks/         # Manifests defining evaluations (by domain or engine)
│   ├── education/
│   ├── laboratory/
│   ├── extraction/
│   └── reasoning/
├── metrics/            # Reusable markdown definitions of metrics (Precision, Recall, Hallucination)
├── scoring/            # Scripts and algorithms to calculate metrics
├── leaderboards/       # Aggregated ecosystem performance tables
├── evaluation/         # Execution frameworks linking data to scoring
├── reports/            # Immutable outputs and evidence of benchmark runs
└── reference/          # Benchmark methodology literature
```

## Standard Benchmark Objects

Every benchmark is defined by a JSON manifest that answers a single question.

*Example Question:* Can the engine extract concepts from a Grade 10 Mathematics PDF?
```json
{
  "benchmark_id": "AX-BENCH-0001",
  "name": "Grade 10 Mathematics Extraction",
  "dataset": "axionyx-data/datasets/raw/education/mathematics",
  "engine": "Extraction Engine",
  "expected_output": "normalized JSON",
  "metrics": ["precision", "recall", "coverage"]
}
```

## Evaluated Layers

Every engine has specific benchmark categories:
* **Extraction Engine:** OCR quality, table/formula/image extraction.
* **Normalization Engine:** Schema compliance, canonical naming, duplicate removal.
* **Validation Engine:** Reference integrity, required fields.
* **Knowledge Engine:** Relationship discovery, ontology accuracy.
* **Application Layer:** 
  * *Mentor:* Teaching accuracy, hallucination rate, curriculum alignment.
  * *ChemIS:* Scientific correctness, provenance preservation.
  * *CoalAssist:* Laboratory workflow accuracy, compliance support.

## License

This project is licensed under the [Apache License 2.0](LICENSE).
