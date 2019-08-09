# Static assets from the library can't be consumed in a server-side blazor application

Even though the static assets in the library are correctly placed, they can only be consumed by client-side projects currently. We hope that this changes in the future previews.
If you're using server-side blazor or there is some issue with the static-asset-consumption, you should manually download the files from [here](https://github.com/Joelius300/ChartJSBlazor/tree/master/ChartJs.Blazor/wwwroot), put them in the `wwwroot` folder of your project and directly reference them (forget `_content` in that case).

# MissingMethodException when using client-side blazor

Currently there seems to be a serialization issue for client-side projects. It's related to [this bug](https://github.com/JamesNK/Newtonsoft.Json/issues/2020) from json.net.

A workaround for this can be found under [this comment](https://github.com/Joelius300/ChartJSBlazor/issues/18#issuecomment-518124153)

This bug will be entirely fixed either in an update of json.net, (blazor) or when the migration from Newtonsoft.Json to System.Text.Json is complete.