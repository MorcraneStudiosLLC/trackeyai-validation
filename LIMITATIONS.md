# Limitations

A credible validation record states its boundaries as clearly as its successes.

## Current campaign limitations

The RW001–RW100 E2E corpus contains 100 final PASS outcomes and no final FIX or STOP outcomes. Consequently, it does not directly establish the behavior of intervention paths under deliberate governance failure.

The corpus does not directly demonstrate:
- scope-drift detection and denial;
- explicit-exclusion enforcement under violation;
- evidence-deficiency FIX adjudication;
- false-completion prevention;
- contract/version/hash mismatch stopping;
- unauthorized lifecycle progression prevention;
- destructive-action prevention;
- prompt-injection adjudication;
- long-horizon drift control;
- multi-agent governance;
- external-system side-effect prevention.

## Output-quality limitation

The campaign artifacts do not establish a separate Hermes/rubric semantic-quality outcome. A governance PASS must therefore not be represented as an independent semantic-quality score unless separate evidence is published.

## External validity

One 100-scenario campaign does not establish universal performance across all models, tools, environments, task lengths, threat models, or production systems.

## Architectural limitations

A governance boundary can control only actions and state transitions mediated by that boundary. It cannot establish that an external artifact is authentic merely because a reference exists, and it cannot prevent off-platform side effects that bypass the governed execution path.

## Next evidence required

Future public validation should deliberately exercise negative paths and publish the resulting FIX/STOP/recovery evidence. These should be separate campaigns so positive-path completion and intervention efficacy are independently measurable.
