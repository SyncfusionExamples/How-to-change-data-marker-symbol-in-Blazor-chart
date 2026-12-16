# How-to-change-data-marker-symbol-in-Blazor-chart.

## Overview

This sample demonstrates how to customize data marker symbols in a Syncfusion [Blazor Charts](https://www.syncfusion.com/blazor-components/blazor-charts) component. The application displays a line chart bound to a collection of data points and enables chart markers for each point in the series. By configuring the marker shape, the sample replaces the default circular marker with a diamond marker, making it easier to visually distinguish charted values and improve chart readability.

The implementation focuses on marker customization that can be applied to chart series when highlighting data points is important for analysis, reporting, or presentation scenarios.

## Features

- **Custom data marker symbols** - Demonstrates how to customize data marker shapes in a Blazor Chart to improve data visualization.
- **Multiple marker types** - Shows the usage of various built-in marker symbols such as Circle, Diamond, Rectangle, Triangle, Pentagon, and InvertedTriangle.
- **Series-level customization** - Applies custom marker symbols to individual chart series for better distinction between data sets.
- **Enhanced data visualization** - Improves chart readability by using visually distinctive marker shapes for data points.
- **Data point identification** - Helps users quickly identify and analyze data values through customized marker representations.
- **Flexible marker configuration** - Demonstrates configuring marker appearance, including symbol type, size, and visibility.
- **Improved chart presentation** - Enhances the overall look and feel of charts with tailored marker designs.
- **Interactive chart experience** - Combines customized markers with chart features such as tooltips, legends, and data labels.
- **Syncfusion Chart integration** - Showcases marker customization capabilities available in the Syncfusion Blazor Chart component.
- **Business reporting scenario** - Provides a practical approach for highlighting important data trends, comparisons, and key performance indicators in charts.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`MarkerSymbol.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `MarkerSymbol.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Code examples

```cshtml

@using Syncfusion.Blazor.Charts

<SfChart>
    <ChartSeriesCollection>
        <ChartSeries DataSource="@ConsumerReports" XName="X" YName="Y" Type="ChartSeriesType.Line">
            <ChartMarker Visible="true" Height="10" Width="10" Shape="ChartShape.Diamond"/>
        </ChartSeries>
    </ChartSeriesCollection>
</SfChart>

@code {
    public class ChartData
    {
        public double X { get; set; }
        public double Y { get; set; }
    }

    public List<ChartData> ConsumerReports = new List<ChartData>
    {
        new ChartData{ X= 20, Y= 28 },
        new ChartData{ X= 25, Y= 20 },
        new ChartData{ X= 30, Y= 30 },
        new ChartData{ X= 35, Y= 27 },
        new ChartData{ X= 40, Y= 15 },
        new ChartData{ X= 45, Y= 35 },
        new ChartData{ X= 50, Y= 30 }
    };
}

```

The following screenshot illustrates the output of the above code snippet.

**Output:**

![](/marker.png)

## References

* **Documentation**: https://help.syncfusion.com/chart-sdk/blazor/charts/data-markers#customization

* **Online example**: https://blazor.syncfusion.com/demos/chart/marker-chart?theme=fluent2
