# Visuals Prose Review

Changed prose:
- Tightened the overview from "bitmap or vector image resource" to "image resources" / "static image resource" so the guide does not overstate `ImageVisual` beyond the public `ImageVisual` API.
- Clarified `Dali::Ui::VisualBase` ownership as one `Dali::Ui::View` plus one `Dali::Ui::Visual::ContainerRangeType`, and noted that moving to another view or container range detaches the previous owner.
- Clarified placement prose around `SetOrigin`, `SetPivot`, size, offsets, and `SetProportionFlags`.
- Added `SetProportionFlags(Dali::Ui::Visual::Transform::ProportionFlags::NONE)` to the badge example to make the pixel-like width, height, and offsets explicit.
- Changed the `Dali::Ui::BorderVisual` prose to mention `SetColor`, `SetBorderSize`, and `SetAntiAliasingEnabled`, instead of implying shared corner/borderline decoration behavior.

Source evidence:
- `repos/dali-ui/dali-ui-foundation/public-api/visuals/visual-base.h` documents that `VisualBase` attaches to a `Dali::Ui::View`, belongs to one view/container range, detaches when added elsewhere, supports sibling-order APIs, and should not be changed during layout calculation.
- `repos/dali-ui/dali-ui-foundation/public-api/views/view.h` documents `AddVisual`, `AddVisuals`, `RemoveVisual`, `GetVisualCount`, and `GetVisualAt`; `AddVisuals` asserts if too many visuals or duplicate visuals are added.
- `repos/dali-ui/dali-ui-foundation/public-api/visuals/visual-properties.h` defines `Dali::Ui::Visual::Transform::ProportionFlags`, including `NONE` and `SIZE_PROPORTIONAL`.
- `repos/dali-ui/dali-ui-foundation/public-api/visuals/color-visual.h` documents `Dali::Ui::ColorVisual`, `SetBlurRadius`, and `SetCutoutPolicy`, and states that color visuals can use corner, squareness, and borderline features.
- `repos/dali-ui/dali-ui-foundation/public-api/visuals/border-visual.h` documents `Dali::Ui::BorderVisual`, `SetBorderSize`, and `SetAntiAliasingEnabled`, and states that border visuals cannot use corner, squareness, or borderline features.
- `repos/dali-ui/dali-ui-foundation/public-api/visuals/image-visual.h`, `animated-image-visual.h`, `gradient-visual.h`, `text-visual.h`, and `lottie-animation-visual.h` confirm the typed setters, getters, playback methods, and property owners used in the examples.
- `repos/dali-ui/dali-ui-foundation/public-api/image/image-enumerations.h`, `animated-image-enumerations.h`, `lottie-animation-enumerations.h`, and `text/text-enumerations.h` confirm the enum values used in the code blocks.
- `repos/dali-ui/samples/visual-base/*.cpp`, `repos/dali-ui/samples/ui-scale/ui-scale-example.cpp`, and UTCs such as `utc-Dali-BorderVisual.cpp`, `utc-Dali-ImageVisual.cpp`, and `utc-Dali-AnimatedImageVisual.cpp` confirm representative typed visual usage.

Remaining concerns:
- This review was source/header based; no compilation was run.
- The draft intentionally keeps compact examples and does not include required include directives or application setup boilerplate.
