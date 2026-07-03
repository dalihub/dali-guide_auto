# animation Evaluation - Trial 1

## Summary

- Status: warning
- Publish ready: true
- Bugs: 0
- Warnings: 1
- Needs review: 0
- Repairable issues: 1

## Issue Counts

| Type | Count |
|---|---:|
| UNKNOWN_BACKTICK_API_TOKEN | 1 |

## Human Review

### 1. UNKNOWN_BACKTICK_API_TOKEN (warning)

- Location: line 43
- Span: `Dali::Ui::Duration(seconds`
- Reason: Backticked API-like token `Dali::Ui::Duration(seconds` could not be resolved.
- Suggested direction: Use a resolvable public API symbol or remove backticks if this is prose.

## Machine Data

- Validation JSON: `cache/app_tier/phase_2_generation/phase_2_4_trials/trial_1/validation/animation.validation.json`
- Source draft: `cache/app_tier/phase_2_generation/phase_2_4_trials/trial_1/drafts/animation.md`
