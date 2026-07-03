# Chart Prose Review

Changed prose:
- Clarified that `Dali::Ui::ChartView::Type` includes line, bar, pie, area, scatter, and gauge, and narrowed the following sentence to "series-backed charts" for `LineSeries`, `BarSeries`, `PieSeries`, and `ScatterSeries`.
- Updated `AppendValue` wording to cover both overloads: one Y value and one X/Y data point.
- Added that unset `Dali::Ui::ChartSection` boundaries extend to the corresponding plot area edge.

Source evidence:
- `repos/dali-ui/dali-ui-components/public-api/chart/chart-view.h` defines `ChartView` as a `View`, `ChartView::New(Type, Vector2)`, chart types `LINE`, `BAR`, `PIE`, `AREA`, `SCATTER`, and `GAUGE`, typed axis/series methods, point/legend/multi-point signals, and `ChartView::Property` constants.
- `repos/dali-ui/dali-ui-components/public-api/chart/chart-series.h` defines `AppendValue(float y)`, `AppendValue(float x, float y)`, and `AppendValues(const std::vector<float>& values)`.
- `repos/dali-ui/dali-ui-components/public-api/chart/chart-section.h` documents rectangular data-coordinate sections, NaN boundary extension, and equal min/max threshold lines.
- `repos/dali-ui/dali-ui-components/integration-api/chart/chart-section-impl.h` initializes section bounds to NaN, and `repos/dali-ui/dali-ui-components/integration-api/chart/chart-renderer.cpp` maps NaN section bounds to plot area edges.
- `repos/dali-ui/samples/chart-view/chart-view-example.cpp` and `repos/dali-ui/samples/chart-view/chart-gallery.cpp` show chart type creation, axis setup, series setup, sections, point selection, multi-point selection, legend tap signals, and property-based interaction toggles.

Remaining concerns:
- The snippets assume an existing `chart` variable in later sections; this is acceptable for section-local examples and was left unchanged to preserve structure.
- The guide keeps property constants in prose only. It does not add `SetProperty` examples because typed setters/getters are preferred where available.
