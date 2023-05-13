The WxChart object allows the use of charts within a `wx.Frame` object, and has similar functionality to the `Chart` object for manipulating data, configuring and styling.

It is built upon the `wx.html2.WebView` object and the instance of this object can be accessed from the `get_webview()` function. For example:

```python
class Frame(wx.Frame):
    def __init__(self):
        super().__init__(None)
        self.SetSize(1000, 500)

        panel = wx.Panel(self)
        sizer = wx.BoxSizer(wx.VERTICAL)
        panel.SetSizer(sizer)

        self.chart = WxChart(panel)

        webview = self.chart.get_webview()

        sizer.Add(webview, 1, wx.EXPAND | wx.ALL)
        sizer.Layout()
        self.Show()
```
