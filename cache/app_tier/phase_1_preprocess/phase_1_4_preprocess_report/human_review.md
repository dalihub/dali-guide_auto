# Preprocess Review

This report validates preprocess inputs before markdown generation.

## Summary

- needs_review: 2
- warning: 32

## Needs Review

- [needs_review] LOW_CONFIDENCE_CATEGORY: Category assignment confidence is low. (dialog)
  - action: Review category rules or add a category assignment override.
- [needs_review] LOW_CONFIDENCE_CATEGORY: Category assignment confidence is low. (navigator)
  - action: Review category rules or add a category assignment override.

## Warning

- [warning] PLANNING_LOW_CONFIDENCE_CATEGORY: Static category assignment confidence is low. (dialog)
  - action: Review the planner evidence and update rules if needed.
- [warning] PLANNING_LOW_CONFIDENCE_CATEGORY: Static category assignment confidence is low. (navigator)
  - action: Review the planner evidence and update rules if needed.
- [warning] PLANNING_MISSING_ENTRY_HEADERS: Document feature has no app entry headers. (application-startup-lifecycle)
  - action: Check whether the feature is truly app-facing or should be supporting/context only.
- [warning] PLANNING_SELECTOR_UNKNOWN_OWNER: Feature selector owner is not a document feature: image. (dynamic-property-info)
  - action: Review the planner evidence and update rules if needed.
- [warning] PLANNING_UNRESOLVED_SUPPORTING_OWNER: Supporting or suppressed feature has no confident owner document feature. (align-enumerations)
  - action: Add a general ownership rule or reviewed override if this feature should be included.
- [warning] PLANNING_UNRESOLVED_SUPPORTING_OWNER: Supporting or suppressed feature has no confident owner document feature. (common)
  - action: Add a general ownership rule or reviewed override if this feature should be included.
- [warning] PLANNING_UNRESOLVED_SUPPORTING_OWNER: Supporting or suppressed feature has no confident owner document feature. (core-enumerations)
  - action: Add a general ownership rule or reviewed override if this feature should be included.
- [warning] PLANNING_UNRESOLVED_SUPPORTING_OWNER: Supporting or suppressed feature has no confident owner document feature. (custom-actor)
  - action: Add a general ownership rule or reviewed override if this feature should be included.
- [warning] PLANNING_UNRESOLVED_SUPPORTING_OWNER: Supporting or suppressed feature has no confident owner document feature. (direction-enums)
  - action: Add a general ownership rule or reviewed override if this feature should be included.
- [warning] PLANNING_UNRESOLVED_SUPPORTING_OWNER: Supporting or suppressed feature has no confident owner document feature. (drawable-actor)
  - action: Add a general ownership rule or reviewed override if this feature should be included.
- [warning] PLANNING_UNRESOLVED_SUPPORTING_OWNER: Supporting or suppressed feature has no confident owner document feature. (image)
  - action: Add a general ownership rule or reviewed override if this feature should be included.
- [warning] PLANNING_UNRESOLVED_SUPPORTING_OWNER: Supporting or suppressed feature has no confident owner document feature. (processor-interface)
  - action: Add a general ownership rule or reviewed override if this feature should be included.
- [warning] PLANNING_UNRESOLVED_SUPPORTING_OWNER: Supporting or suppressed feature has no confident owner document feature. (property-bridge)
  - action: Add a general ownership rule or reviewed override if this feature should be included.
- [warning] PLANNING_UNRESOLVED_SUPPORTING_OWNER: Supporting or suppressed feature has no confident owner document feature. (size-negotiation)
  - action: Add a general ownership rule or reviewed override if this feature should be included.
- [warning] SELECTOR_OWNER_SUPPRESSED_BY_CONFIG: Feature selector owner is suppressed by config override. (dynamic-property-info)
  - action: No action required if the config override is intentional.
- [warning] SELECTOR_OWNER_PRUNED_BY_FORCE_INCLUDE: Feature selector owner was pruned because an explicit class feature owns its nearest directory. (animated-image-view)
  - action: No action required if the config override is intentional.
- [warning] SELECTOR_OWNER_PRUNED_BY_FORCE_INCLUDE: Feature selector owner was pruned because an explicit class feature owns its nearest directory. (animated-image-view-property-index)
  - action: No action required if the config override is intentional.
- [warning] SELECTOR_OWNER_PRUNED_BY_FORCE_INCLUDE: Feature selector owner was pruned because an explicit class feature owns its nearest directory. (image-view)
  - action: No action required if the config override is intentional.
- [warning] SELECTOR_OWNER_PRUNED_BY_FORCE_INCLUDE: Feature selector owner was pruned because an explicit class feature owns its nearest directory. (image-view-property-index)
  - action: No action required if the config override is intentional.
- [warning] SELECTOR_OWNER_PRUNED_BY_FORCE_INCLUDE: Feature selector owner was pruned because an explicit class feature owns its nearest directory. (lottie-animation-view)
  - action: No action required if the config override is intentional.
- [warning] SELECTOR_OWNER_PRUNED_BY_FORCE_INCLUDE: Feature selector owner was pruned because an explicit class feature owns its nearest directory. (lottie-animation-view-property-index)
  - action: No action required if the config override is intentional.
- [warning] SELECTOR_OWNER_PRUNED_BY_FORCE_INCLUDE: Feature selector owner was pruned because an explicit class feature owns its nearest directory. (group-selectable-view)
  - action: No action required if the config override is intentional.
- [warning] SELECTOR_OWNER_PRUNED_BY_FORCE_INCLUDE: Feature selector owner was pruned because an explicit class feature owns its nearest directory. (interactive-view)
  - action: No action required if the config override is intentional.
- [warning] SELECTOR_OWNER_PRUNED_BY_FORCE_INCLUDE: Feature selector owner was pruned because an explicit class feature owns its nearest directory. (selectable-view)
  - action: No action required if the config override is intentional.
- [warning] SELECTOR_OWNER_PRUNED_BY_FORCE_INCLUDE: Feature selector owner was pruned because an explicit class feature owns its nearest directory. (selection-group)
  - action: No action required if the config override is intentional.
- [warning] SELECTOR_OWNER_PRUNED_BY_FORCE_INCLUDE: Feature selector owner was pruned because an explicit class feature owns its nearest directory. (state-event)
  - action: No action required if the config override is intentional.
- [warning] SELECTOR_OWNER_PRUNED_BY_FORCE_INCLUDE: Feature selector owner was pruned because an explicit class feature owns its nearest directory. (view)
  - action: No action required if the config override is intentional.
- [warning] UNKNOWN_PLANNER_ROLE: Role inference rule emits a role without a configured section hint. (role:impl)
  - action: Add the role to role_section_hints or fix the role inference rule.
- [warning] UNKNOWN_PLANNER_ROLE: Role inference rule emits a role without a configured section hint. (role:interface)
  - action: Add the role to role_section_hints or fix the role inference rule.
- [warning] MISSING_ENTRY_HEADER: feature_spec has no entry header. (application-startup-lifecycle)
  - action: Review document_plan entry header selection.
- [warning] NO_SAMPLE_EVIDENCE: No matching sample path was found for this feature. (image-loader)
  - action: This may be acceptable; add samples or improve sample matching if examples are needed.
- [warning] NO_SAMPLE_EVIDENCE: No matching sample path was found for this feature. (styles)
  - action: This may be acceptable; add samples or improve sample matching if examples are needed.

## Decisions

- animation: category=animation-motion (category_override)
- application-startup-lifecycle: category=application-framework (category_override)
- canvas-view: category=views-components (static_category_rule)
- chart: category=input-interaction (static_category_rule)
- configuration: category=styling-theme-config (static_category_rule)
- dialog: category=uncategorized (static_category_fallback)
- focus-manager: category=input-interaction (static_category_rule)
- gradient: category=images-visuals (static_category_rule)
- image-loader: category=images-visuals (static_category_rule)
- image-view: category=views-components (category_override)
- input: category=input-interaction (static_category_rule)
- layouts: category=layout-sizing (static_category_rule)
- navigator: category=uncategorized (static_category_fallback)
- render-effects: category=images-visuals (static_category_rule)
- scroll-views: category=input-interaction (static_category_rule)
- styles: category=styling-theme-config (static_category_rule)
- text: category=text (static_category_rule)
- text-button: category=text (static_category_rule)
- text-controls: category=views-components (static_category_rule)
- text-fit: category=text (static_category_rule)
- text-font-variation: category=text (static_category_rule)
- text-style: category=styling-theme-config (static_category_rule)
- traits: category=utilities (static_category_rule)
- types: category=utilities (static_category_rule)
- view: category=views-components (category_override)
- view-effects: category=images-visuals (static_category_rule)
- visuals: category=images-visuals (static_category_rule)
- web-view: category=views-components (static_category_rule)
- <global>: llm_usage category_requests=0 ownership_requests=0 estimated_input_tokens=0 (document_plan_llm_usage)
- <global>: feature_selection source=cli decisions=1 issues=0 (feature_selection_report)
- actors -> view: document_feature_rules.merge_into -> view (supporting_features)
- adaptor-framework -> application-startup-lifecycle: document_feature_rules.merge_into -> application-startup-lifecycle (supporting_features)
- align-enumerations: document_feature_rules.suppress ->  (supporting_features)
- camera-view -> view: document_feature_rules.suppress -> view (supporting_features)
- common: document_feature_rules.suppress ->  (supporting_features)
- custom-actor: document_feature_rules.suppress ->  (supporting_features)
- drawable-actor: document_feature_rules.suppress ->  (supporting_features)
- image: document_feature_rules.suppress ->  (supporting_features)
- image-view-types -> image-view: document_feature_rules.merge_into -> image-view (supporting_features)
- size-negotiation: document_feature_rules.suppress ->  (supporting_features)
- trait -> view: document_feature_rules.merge_into -> view (supporting_features)
- ui-state -> view: document_feature_rules.merge_into -> view (supporting_features)
- view-impl -> view: document_feature_rules.extension_surfaces -> view (supporting_features)

## Follow-Up Notes

- `document_feature_rules` in `doc_config.yaml` is the canonical location for document ownership, suppress, merge, and extension-surface policy.
- Context feature extraction is intentionally separated from Phase 1.6; feature-specific hardcoded context fallbacks should not be reintroduced.
