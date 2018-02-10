# Getting Started
The CSIRTG Firehose is a realtime stream of indicators from CSIRTG. This is a premium feature, which is activated for your each of your tokens immediately after subscribing via the [Plans](https://csirtg.io/plans) page. Once subscribed the [csirtg-firehose](https://github.com/csirtgadgets/csirtgsdk-py/blob/master/csirtgsdk/firehose.py) and [csirtg-correlator](https://github.com/csirtgadgets/csirtgsdk-py/blob/master/examples/correlation.py) tools included with the [PythonSDK](python-sdk) can be used as example frameworks for working with the data being streamed over websockets.

Once you've subscribed, be sure to check-out our example 'correlated' feed in the [Marketplace](https://csirtg.io/marketplace/CSIRTGadgets/feeds/correlated). A very simple, but great example of what you can do with access to real-time data.

```bash
$ pip install csirtgsdk
$ export CSIRTG_TOKEN=1234
$ csirtg-firehose
```

[![YouTube](https://img.youtube.com/vi/YbUOP6KoXhs/0.jpg)](https://www.youtube.com/watch?v=YbUOP6KoXhs)