# visuals Evaluation - Trial 1

## Summary

- Status: needs_repair
- Publish ready: false
- Bugs: 1
- Warnings: 0
- Needs review: 0
- Repairable issues: 1

## Issue Counts

| Type | Count |
|---|---:|
| SCOPED_VALUE_OWNER_MISMATCH | 1 |

## Human Review

### 1. SCOPED_VALUE_OWNER_MISMATCH (bug)

- Location: line 130
- Span: `Dali::Ui::CutoutPolicy::CUTOUT_VIEW_WITH_CORNER_RADIUS`
- Reason: Dali::Ui::CutoutPolicy::CUTOUT_VIEW_WITH_CORNER_RADIUS could not be resolved with that exact owner/value combination.
- Suggested direction: Use the exact public owner and value from the API index; do not infer enum/property owners from naming alone.

## Machine Data

- Validation JSON: `cache/app_tier/phase_2_generation/phase_2_4_trials/trial_1/validation/visuals.validation.json`
- Source draft: `cache/app_tier/phase_2_generation/phase_2_4_trials/trial_1/drafts/visuals.md`
