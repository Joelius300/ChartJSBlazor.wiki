# MissingMethodException when using client-side blazor

Currently there seems to be a serialization issue for client-side projects. It's related to [this bug](https://github.com/JamesNK/Newtonsoft.Json/issues/2020) from json.net.

A workaround for this can be found under [this comment](https://github.com/Joelius300/ChartJSBlazor/issues/18#issuecomment-518124153)

This bug will be entirely fixed either in an update of json.net, (blazor) or when the migration from Newtonsoft.Json to System.Text.Json is complete.