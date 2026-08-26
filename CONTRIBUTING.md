# Contributing to Crystal Rule Lab

Crystal Rule Lab is intended for transparent materials-science learning and reproducible research prototyping. Contributions should make the relationship between source data, representation, prediction, and uncertainty easier to inspect rather than merely adding a more opaque score.

## Before opening a pull request

Describe the scientific question, the source dataset and license, the expected schema, and the validation protocol. For a new property module, include a provenance note, an explicit target definition, units and condition metadata, a declared train/test split, uncertainty behavior, out-of-domain behavior, and a statement of what the result must not be interpreted as.

Run the standard checks:

```bash
pnpm test
pnpm check
pnpm build
```

If the change affects the interface, verify the main flow on a desktop viewport and a narrow mobile viewport. If it changes a database schema, include the inspected migration SQL and describe the required MySQL/TiDB migration step. Do not include `.env` files, credentials, local logs, node_modules, generated build output, or private datasets in a pull request.

## Suggested extension areas

Peers can add new source-backed teaching records, improve CIF symmetry and disorder handling, add calibrated uncertainty models, introduce independently validated property modules, improve experimental condition matching, or add catalogue filters backed by explicit source metadata. Each extension should preserve the distinction between measured, computed, inferred, and instructional values.

## Data and citation policy

Never fabricate measurements, reviews, ratings, testimonials, or validation results. Keep source identifiers and DOI links whenever the license permits. Cite the original papers and dataset documentation in `README.md` or a relevant `research/` note. If a source field is unavailable, represent it as unknown and explain the limitation in the UI or report.

## Review checklist

A reviewer should be able to answer: What is the source? What exactly is the target? Which records were held out? What happens outside the model domain? Which values are raw, normalized, inferred, or instructional? Can another person reproduce the result with the commands in the README? If any answer is unclear, revise the change before merging.
