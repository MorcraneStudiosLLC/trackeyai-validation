# Governance Architecture

TrackeyAI's validation model separates probabilistic execution from workflow authority.

```text
Approved mission / requirements / constraints
                    |
                    v
             AI agent execution
                    |
                    v
          observed work + evidence
                    |
                    v
       governance evaluation boundary
                    |
          +---------+---------+
          |         |         |
         PASS      FIX       STOP
          |         |         |
          v         v         v
   governed state  correction  halt
      progression    path
```

The architecture is intended to retain the governed mission independently of the agent's own assertions about completion or next state.

The current RW001–RW100 corpus directly validates successful governed PASS/closure and evidence persistence. Separate negative-path campaigns are required to validate FIX/STOP intervention efficacy.
