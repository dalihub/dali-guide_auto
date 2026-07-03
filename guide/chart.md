---
title: Chart
sidebar_label: Chart
category: input-interaction
---

# Chart

`Dali::Ui::ChartView` displays interactive charts as a `Dali::Ui::View`-based component in dali-ui applications.

## Table of Contents

- [Create a Chart View](#create-a-chart-view)
- [Configure Axes](#configure-axes)
- [Build and Update Bar Series](#build-and-update-bar-series)
- [Highlight Data Regions](#highlight-data-regions)
- [Handle Chart Interaction](#handle-chart-interaction)

## Create a Chart View

Create a `Dali::Ui::ChartView` with a chart type and size, then configure it with typed dali-ui chart objects such as `Dali::Ui::ChartAxis` and `Dali::Ui::BarSeries`.

```cpp
Dali::Ui::ChartView chart =
  Dali::Ui::ChartView::New(Dali::Ui::ChartView::Type::BAR,
                           Dali::Vector2(640.0f, 360.0f));

chart.SetTitle(Dali::String("Quarterly Revenue"));

Dali::Ui::ChartAxis xAxis = Dali::Ui::ChartAxis::New();
xAxis.SetTitle(Dali::String("Quarter"));
xAxis.SetLabels({
  Dali::String("Q1"),
  Dali::String("Q2"),
  Dali::String("Q3"),
  Dali::String("Q4")
});
chart.SetXAxis(xAxis);

Dali::Ui::ChartAxis yAxis = Dali::Ui::ChartAxis::New();
yAxis.SetTitle(Dali::String("Revenue"));
yAxis.SetAutoRange(false);
yAxis.SetMinLimit(0.0f);
yAxis.SetMaxLimit(500.0f);
chart.SetYAxis(yAxis);

Dali::Ui::BarSeries revenue = Dali::Ui::BarSeries::New();
revenue.SetColor(Dali::Vector4(0.18f, 0.45f, 0.95f, 1.0f));
revenue.AppendValues({120.0f, 240.0f, 310.0f, 420.0f});

chart.AddSeries(revenue);
```

`Dali::Ui::ChartView::Type` selects the chart family, including line, bar, pie, area, scatter, and gauge. For series-backed charts, use dali-ui series handles such as `Dali::Ui::LineSeries`, `Dali::Ui::BarSeries`, `Dali::Ui::PieSeries`, and `Dali::Ui::ScatterSeries`.

## Configure Axes

Use `Dali::Ui::ChartAxis` for axis titles, category labels, numeric limits, grid lines, and axis styling. Prefer typed setters and getters such as `SetMinLimit`, `SetMaxLimit`, `SetGridDash`, and `GetGridDash`.

```cpp
Dali::Ui::ChartAxis valueAxis = Dali::Ui::ChartAxis::New();

valueAxis.SetTitle(Dali::String("Amount"));
valueAxis.SetAutoRange(false);
valueAxis.SetMinLimit(0.0f);
valueAxis.SetMaxLimit(1000.0f);
valueAxis.SetMinStep(100.0f);
valueAxis.SetDataPadding(0.05f);

valueAxis.SetShowGridLines(true);
valueAxis.SetGridColor(Dali::Vector4(0.82f, 0.84f, 0.87f, 1.0f));
valueAxis.SetGridDash(6.0f, 3.0f);

valueAxis.SetAxisLineColor(Dali::Vector4(0.16f, 0.18f, 0.22f, 1.0f));
valueAxis.SetAxisLineWidth(2.0f);
valueAxis.SetLabelSize(10.0f);
valueAxis.SetLabelsRotation(0.0f);

float dashLength = 0.0f;
float gapLength  = 0.0f;
valueAxis.GetGridDash(dashLength, gapLength);

chart.SetYAxis(valueAxis);
```

For category-style X axes, call `SetLabels` with the visible labels. For numeric axes, use `SetAutoRange`, `SetMinLimit`, `SetMaxLimit`, and `SetMinStep` to control scale selection.

## Build and Update Bar Series

`Dali::Ui::BarSeries` extends `Dali::Ui::ChartSeries` with bar-specific styling. Use `AppendValues` for a batch of Y values, `AppendValue` for one Y value or one X/Y data point, and bar setters for color, grouping, stacking, and data labels.

```cpp
Dali::Ui::BarSeries sales = Dali::Ui::BarSeries::New();

sales.SetColor(Dali::Vector4(0.05f, 0.55f, 0.43f, 1.0f));
sales.SetBarGroupWidth(0.72f);
sales.SetStacked(false);

sales.SetDataLabelsVisible(true);
sales.SetDataLabelFormat(Dali::String("%.0f"));
sales.SetDataLabelColor(Dali::Vector4(0.08f, 0.09f, 0.11f, 1.0f));
sales.SetDataLabelSize(9.0f);

sales.AppendValues({86.0f, 128.0f, 164.0f});
sales.AppendValue(3.0f, 192.0f);

const bool labelsVisible = sales.IsDataLabelsVisible();
const float groupWidth   = sales.GetBarGroupWidth();

chart.AddSeries(sales);
```

`SetDataLabelFormat` accepts the format string used for numeric labels. Use `SetStacked(true)` when multiple bar series should be stacked rather than grouped.

## Highlight Data Regions

Use `Dali::Ui::ChartSection` to mark a rectangular range in chart data coordinates. A section can use fill and stroke styling, equal min and max values can represent threshold lines, and unset boundaries extend to the corresponding plot area edge.

```cpp
Dali::Ui::ChartSection targetBand = Dali::Ui::ChartSection::New();

targetBand.SetXMin(1.0f);
targetBand.SetXMax(3.0f);
targetBand.SetYMin(250.0f);
targetBand.SetYMax(400.0f);

targetBand.SetFillColor(Dali::Vector4(0.96f, 0.78f, 0.24f, 0.22f));
targetBand.SetStrokeColor(Dali::Vector4(0.88f, 0.58f, 0.10f, 1.0f));
targetBand.SetStrokeWidth(1.5f);

const float lowerLimit = targetBand.GetYMin();
const float upperLimit = targetBand.GetYMax();

chart.AddSection(targetBand);
```

For threshold-style overlays, set `SetXMin` and `SetXMax` to the same value for a vertical marker, or set `SetYMin` and `SetYMax` to the same value for a horizontal marker.

## Handle Chart Interaction

`Dali::Ui::ChartView` exposes point and legend signals for input-driven chart behavior. `Dali::Ui::ChartPointEventArgs` provides the selected series index, point index, data coordinates, series name, and X label.

```cpp
class ChartInteractionController : public Dali::ConnectionTracker
{
public:
  void Connect(Dali::Ui::ChartView chart)
  {
    chart.DataPointSelectedSignal().Connect(
      this,
      &ChartInteractionController::OnDataPointSelected);

    chart.MultiPointSelectedSignal().Connect(
      this,
      &ChartInteractionController::OnMultiPointSelected);

    chart.LegendItemTappedSignal().Connect(
      this,
      &ChartInteractionController::OnLegendItemTapped);
  }

private:
  void OnDataPointSelected(const Dali::Ui::ChartPointEventArgs& args)
  {
    mSelectedSeriesIndex = args.seriesIndex;
    mSelectedPointIndex  = args.pointIndex;
    mSelectedX           = args.dataX;
    mSelectedY           = args.dataY;
    mSelectedSeriesName  = args.seriesName;
    mSelectedXLabel      = args.xLabel;
  }

  void OnMultiPointSelected(const Dali::Ui::ChartPointEventArgs& args)
  {
    mSelectedSeriesIndex = args.seriesIndex;
    mSelectedPointIndex  = args.pointIndex;
    mSelectedX           = args.dataX;
    mSelectedY           = args.dataY;
  }

  void OnLegendItemTapped(int seriesIndex, bool visible)
  {
    mLegendSeriesIndex = seriesIndex;
    mLegendVisible     = visible;
  }

  int          mSelectedSeriesIndex{-1};
  int          mSelectedPointIndex{-1};
  float        mSelectedX{0.0f};
  float        mSelectedY{0.0f};
  Dali::String mSelectedSeriesName;
  Dali::String mSelectedXLabel;
  int          mLegendSeriesIndex{-1};
  bool         mLegendVisible{false};
};
```

For property-driven configuration paths, chart interaction and display property constants are owned by `Dali::Ui::ChartView::Property`, including `Dali::Ui::ChartView::Property::TOUCH_ENABLED`, `Dali::Ui::ChartView::Property::HOVER_ENABLED`, `Dali::Ui::ChartView::Property::SHOW_TOOLTIP`, `Dali::Ui::ChartView::Property::SHOW_LEGEND`, and `Dali::Ui::ChartView::Property::SHOW_GRID`.
