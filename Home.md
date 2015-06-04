Welcome to the open-waveform-format wiki!

## Purpose ##

The Open Waveform Format (OWF) is meant to enable medical and other data acquisition device vendors to easily interoperate. It specifies an easily-implementable format using HTTP as a transport layer. Key features of the format:

  * Support for HTTP transport to allow simple authorization, forwarding, proxying, and caching.
  * MIME types ( `application/x-owf+json` and `application/x-owf+binary` ) to identify modes of packaging.
  * Self-contained schema for identifying data sources, data acquisition devices, and signals from the devices.

For more information on the encodings, check:
 * [[JSON format|OWF JSON Format]]
 * [[Binary format|OWF Binary Format]]

## Key concepts ##

_Channels_ are data sources--say, a patient bed.

_Namespaces_ are views onto a data source, typically one per acquiring device. They are collections of zero or more signals, zero or more have events, a start time (`t0`), and a duration (`dt`).

_Signals_ are streams of data from a namespace, like a blood pressure or ECG lead 2 or similar. Signals have a unit of measure, and some number of samples associated with them.

_Samples_ are scalar samples (floats) of some value of interest. They are equally-spaced on the open-ended interval [ `t0`, `t0`+`dt`). Their value is specified by their parent signal's unit.

_Events_ are discrete happenings on a given namespaces. They are made up of a reporting time and a textual message.

_Alarms_ are important events, like a device alarm.

Units of measure are as defined by [[The Unified Code For Units Of Measure|http://unitsofmeasure.org/ucum.html#section-Base-Units]].

## Target use cases ##

OWF is meant to be used by devices directly reporting home measurements, or by devices functioning as data aggregators from several acquisition devices and reporting to other systems for data processing.

OWF is meant to be used for both streaming and periodic batch transmission of collected data.

OWF is not meant for use by non-networked devices, or by embedded devices with very limited computational ability.

## FAQ ##

_Why use HTTP as a transport layer?_

The HTTP protocol is well-tested, simple, documented, and has several features that are useful:

* Mechanisms for forwarding requests transparently
* Mechanisms for transparent encryption (HTTPS)
* Mechanisms for transparent compression (gzip)
* Well-defined and plentiful [status codes](http://en.wikipedia.org/wiki/List_of_HTTP_status_codes) for signalling the outcome of requests
* Connection [keep alive](http://en.wikipedia.org/wiki/HTTP_persistent_connection) is defined

Reinventing these concepts in a fully-custom binary transport, or bolting them on after-the-fact to a textual format predating the Internet is counterproductive.

_Why is there no mention of device display settings?_

It is our belief that relaying the filtering, waveform color, zoom level, grid settings, or any other such presentation-layer information is outside the scope of a format designed for machine consumption. Additionally, standards supporting those features violate the principles of separation of concerns, and burden both integrators and implementors. Better to do one thing and do it well.

_Why are samples specified as floating-point numbers?_

Sampling done with integers always ends transformed into floating-point for most processing and nearly all modern display. There is no reason not to get that done earlier in the pipeline.

Additionally, mapping an integer value back into a useful numerical value requires knowledge of the sampling characteristics of the device. It requires knowing what the proper offset and scaling values of the integer are, and also what the various sentinel values (out of range, no signal, etc.) are. It also means deciding what size of integer is appropriate (8? 16? 32? 64?), whether or not its signed, and so on.

This additional information must be tracked outside of the signal itself, and so it's difficult to bring on new devices without either a) having that calibration information known to receivers or b) sending that information along in the signal.

_How do we show device out-of-range or no-signal conditions?_

We suggest the following mappings for special conditions on signals:

* `NaN` for device malfunction or no-signal. This may be augmented by an event/alarm sent on that devices namespace with specifics.
* `-Infinity` for device under-range conditions.
* `+Infinity` for device over-range conditions.

These are all dealt with in a very straightfoward manner in display and processing code, whereas integer sentinel values require special lookups and transforms, increasing the chance for error.

_Why do you have a binary encoding?_

There are cases where the overhead of a JSON parser is not appropriate or desired--in this case, it is useful to have a binary format that can be parsed. It also allows us to make fewer compromises between the two forms--if you need speed use the binary format, for all other cases use the JSON. The capabilities (and structure, wherever possible) are identical.

_Why do you have a JSON encoding?_

JSON is the native object definition spoken by web browsers. Additionally, it has clearer-defined parsing semantics than HL7 or XML. It compactly represents nested key-value trees, supports Unicode, and has proven quite stable. In comparison with protocol buffers, msgpack, or anything else, it has good native support in all modern programming languages and environments.

JSON *does* have a lack of flexibility with representing the special-case values of floating-point numbers, however it is simple and legal in the format to represent those numbers as strings. Then, unpacking them becomes a simple `Array.map(data, Number.parseFloat)` operation. It also makes encoding simple for any languages that support annotated serialization.

Note also that the JSON format is equally useful in the traditional HTTP transmission mode as well as being used in websockets for realtime streaming to browsers.