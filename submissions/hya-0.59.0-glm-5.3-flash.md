# hya 0.59.0 on glm-5.3-flash

- Harness name: hya
- Version: 0.59.0
- Model: glm-5.3-flash
- Public dashboard link: https://8082-00b94691-e1f6-43b5-a12b-156a51987566.runta.dev
- X account (optional): @ChronoFoundry

## Notes

### Run configuration
- **Harness:** [hya](https://github.com/chrono-foundry/hya) 0.59.0, an open-source multi-agent coding runtime written in Rust, run as a Runta custom external agent (`custom_agent:CustomAgent`).
- **Dataset:** `frontier-harness-eval/frontier-harness-eval-lite` (25 tasks × 4 attempts = 100 trials) on Runta Evaluations, 4 concurrent trials, timeout multiplier 1.0.
- **Model & provider:** `glm-5.3-flash` through the Z.ai Coding API (`https://api.z.ai/api/coding/paas/v4`), `reasoning_effort=max`.
- **Reruns:** 7 trials hit `EnvironmentStartTimeoutError` and were rerun in the same job. In the rerun, `pytorch-model-cli__6vGCuWo` exited with `NonZeroAgentExitCodeError` (reward `0.0`) and was rerun once more; its final rollout also scored `0.0`. The replaced rollouts remain listed under each trial's `retry_ids` on the dashboard.

### Observed summary
Computed from each trial's `result.json` with the rules in `leaderboard/scripts/build-submissions.mjs` and `leaderboard/src/lite.js`, at the Arena's Baseten list price for GLM-5.3-Flash (`$0.15 / $0.03 / $0.50` per 1M input / cached input / output tokens).

| Metric | Value |
| --- | --- |
| Scored trials | 100 / 100 |
| Pass@1 | **83 / 100 (83.0%)** |
| Tasks solved | 24 / 25 |
| Prompt cache hit rate | **93.20%** (`44,955,072 / 48,234,134` input tokens) |
| Output tokens | `2,014,358` |
| Estimated cost (Arena list price) | **$2.85** total · `$0.0285` / task · **$0.0343** / pass |
| Time (trial start to finish) | `11m 32s` / task · `13m 54s` / pass |

This run was first submitted in issue #39.
