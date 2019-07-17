You can influence the chart behavior when clicking on an item in the Legend. By default the item's dataset is hidden. To change this behavior you must:

1. Create a Javascript file in your `wwwroot` folder and reference it in `_Host.cshtml`.

```javascript
<script src="SampleJsInterop.js" type="text/javascript" language="javascript"></script>
```

2. In your Javascript file, attach a named function under the window object. You can create a namespace to better organize your functions.

```javascript
window.SampleFunctions = { HideOtherDatasetsFunc: function(e, legendItem) { var index = legendItem.datasetIndex; var ci = this.chart;

 for (var i = 0; i < ci.config.data.datasets.length; i++) {

     if (i !== index) {
         var meta = ci.getDatasetMeta(i);
         meta.hidden = meta.hidden === null ? !ci.data.datasets[i].hidden : null;
     }
 }

 // We hid some datasets. Therefore, re-render the chart.
 ci.update();
} };
```

3. Back in your C# code, add/extend the chart's config options legend object such that the `OnClick` property contains the namespace and the name of your custom Javascript function.

```csharp
Legend = new Legend()
{
    OnClick = "SampleFunctions.HideOtherDatasetsFunc"
}
```

At runtime the "namespace.functionName" is replaced with a matching function and passed to ChartJs.

* **Note:** If, at runtime, a function matching "namespace.functionName" cannot be found, the default click handler will be used (defined in `Chart.defaults.global.legend.onClick`).

* **BTW:** controlling the legend item filtering, mouse hover handling and label generation is done similarly. Just add the Javascript function and reference it in the legend.