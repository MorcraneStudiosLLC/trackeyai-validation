# Validation Methodology

## Principle

TrackeyAI validation uses an evidence-first method. Claims are bounded by what the recorded artifacts actually demonstrate.

## Evidence unit

The campaign's atomic evidence unit is an RW test artifact (`RW001` through `RW100`). Campaign-level findings are derived from those artifacts and campaign progress metadata.

## Derivation rules

A public claim must identify:
1. the observed field or artifact;
2. the measured result derived from it;
3. the interpretation being made;
4. any limitation on that interpretation.

Unknown or absent values are not inferred. Where the evidence does not establish a result, the correct value is **NOT ESTABLISHED BY EVIDENCE**.

## Campaign integrity checks

The completed analysis checked:
- expected versus found RW count;
- missing and duplicate RW IDs;
- JSON parseability;
- campaign completion state;
- governance decisions;
- lifecycle closure;
- provenance consistency;
- candidate industry-failure-mode mappings.

## Mapping standard

Industry failure-mode mappings use four strengths:

- **DIRECT** — the test artifact directly exercises or records the relevant mechanism/behavior.
- **SUPPORTING** — the artifact supports part of the mechanism but does not directly test the full failure mode.
- **INDIRECT** — contextual relationship only.
- **NOT_SUPPORTED** — the evidence does not support the mapping.

Mappings are not strengthened because a result is favorable.

## Current corpus

The current E2E campaign is primarily positive-path governed execution. Its strongest direct external failure-mode mapping is persistence/auditability of per-test artifacts. Prompt motifs may relate indirectly to other failure modes, but a PASS artifact is not automatically proof that a corresponding adversarial control was exercised.

## Reproducibility

The public corpus should retain:
- campaign ID;
- source Git pin;
- run IDs;
- submission IDs where present;
- source filenames;
- recorded governance decision and lifecycle state;
- provenance timestamps;
- derivation scripts or transparent derivation rules.

Public evidence must be sanitized only for legitimate secrets or sensitive data, never to improve the apparent result.
