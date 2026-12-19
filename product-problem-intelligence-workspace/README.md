[README.md](https://github.com/user-attachments/files/36581531/README.md)

# Product Problem Intelligence Workspace

A single-page workspace for structured product teardowns. Analyse a real product, log user problems, map features to outcomes, separate evidence from assumptions, and generate a ranked product opportunity report.

## Workflow

1. **Teardown**: who the product serves, its model, job to be done and core bet.
2. **User problems**: score each problem for severity and frequency (1–5).
3. **Feature → outcome map**: rate each feature's fit as Strong, Partial or Gap.
4. **Evidence tracker**: mark claims Verified, Observed, Assumption or Refuted, with source and next test.
5. **Opportunity report**: problems ranked by severity × frequency, weighted by evidence coverage and feature gaps.

## Scoring

`priority = severity × frequency × (0.4 + 0.6 × evidence coverage) × (1 + 0.15 × gap features + 0.05 × partial features)`

Verified counts 1.0, Observed 0.7, Assumption 0, Refuted excluded.

## Run it

Open `index.html` in a browser. No build step or dependencies. Edits are saved in your browser's localStorage.

The bundled example (Notion) is a set of starting hypotheses, not research findings. Replace it with your own product and evidence.
