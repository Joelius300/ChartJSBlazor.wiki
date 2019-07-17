Here's a few instructions to quickly get started with ChartJs.Blazor

1. Create a new Blazor project: In the New Project Dialog choose Visual C# -> Cloud -> ASP.NET Core Web Application, give your project a nice name and in the dialog that pops up select any of the Blazor projects flavors. Let's say you went with the simplest one, without any backend project.

2. Reference the ChartJsBlazor NuGet package. Here's the link: https://www.nuget.org/packages/ChartJsBlazor/ (Todo: Currently not available)

3. In you .razor file, add the following code:

```csharp
@using ChartJs.Blazor.Charts
@using ChartJs.Blazor.ChartJS.PieChart
@using ChartJs.Blazor.ChartJS.Common.Properties

<h1>Pie Chart</h1>

<ChartJsPieChart @ref="_pieChartJs" Config="@_config" Width="600" Height="300" />

@code {
private PieChartConfig _config;
private ChartJsPieChart _pieChartJs;

protected override void OnInit()
{
    _config = new PieChartConfig
    {
        CanvasId = "myFirstPieChart",
        Options = new PieChartOptions
        {
            Title = new OptionsTitle
            {
                Display = true,
                Text = "Sample chart from Blazor"
            },
            Responsive = true,
            Animation = new DoughnutAnimation
            {
                AnimateRotate = true,
                AnimateScale = true
            }
        }
    };

    _config.Data.Labels = new List<string> { "A", "B", "C", "D" };

    var pieSet = new PieChartDataset
    {
        BackgroundColor = new[] { "#ff6384", "#55ee84", "#4463ff", "#efefef" },
        Data = new List<int> { 4, 5, 6, 7 },                // this will be removed and shouldn't be possible
        Label = "Light Red",
        BorderWidth = 0,
        HoverBackgroundColor = new[] { "#f06384" },
        HoverBorderColor = new[] { "#f06384" },
        HoverBorderWidth = new[] { 1 },
        BorderColor = "#ffffff",
    };

    _config.Data.Datasets = new List<PieChartDataset>();    // this will be removed and shouldn't be possible
    _config.Data.Datasets.Add(pieSet);
}
}
```

4. In your `_Host.cshtml` file add this code to have `moment.js` with the locales:

```html
link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/9.15.8/styles/default.min.css">
<script src="https://cdnjs.cloudflare.com/ajax/libs/moment.js/2.24.0/moment-with-locales.min.js"
        integrity="sha256-AdQN98MVZs44Eq2yTwtoKufhnU+uZ7v2kXnD5vqzZVo="
        crossorigin="anonymous">
</script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/2.8.0/Chart.min.js"></script>
<script src="~/ChartJs.Blazor/ChartJsInterop.js" type="text/javascript" language="javascript"></script>
```

or this code if you want the bundled version of `Chart.Js`, but without the locales of `moment.js` (`moment.js` itself is then included in the bundle):

```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/9.15.8/styles/default.min.css">
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/2.8.0/Chart.bundle.min.js"></script> <!--Contains moment.js for time axis-->
<script src="~/ChartJs.Blazor/ChartJsInterop.js" type="text/javascript" language="javascript"></script>
```

5. Run the Blazor app and marvel at the beauty of ChartJsBlazor.

* Hint: Say you want to add some Javascript handlers. Put your Javascript file in the `wwwroot` folder and reference the Javascript file in the `_Host.cshtml` file, like you did in step 4.

* Hint: Here's a super easy Bubble Chart sample: https://github.com/mariusmuntean/ChartJs.Blazor/tree/master/samples/Demo1/NuGet.Demo1 (Todo: Add correct link)

* **Pro Tip:** currently the chart might disappear if you navigate away from it and then come back. My remedy is to just call the chart's `Reload()` method in the page's `OnAfterRender()` method. A PR that fixes this permanently would make me very happy.

* **Pro Tip 2:** Read the [Chart.Js](https://www.chartjs.org/docs/latest/charts/) documentation to understand how each chart works.