Welcome to the open-waveform-format wiki!

== Purpose ==

The Open Waveform Format (OWF) is meant to enable medical and other data acquisition device vendors to easily interoperate. It specifies an easily-implementable format using HTTP as a transport layer. Key features of the format:

  * HTTP transport to allow simple authorization, forwarding, proxying, and caching.
  * MIME types ( `application/x-omf+JSON` and `application/x-omf+binary` ) to identify modes of packaging.
  * Self-contained schema for identifying data sources, data acquisition devices, and signals from the devices.

== Key concepts ==

_Channels_ are data sources--say, a patient bed.

_Namespaces_ are views onto a data source, typically one per acquiring device. They are collections of zero or more signals, zero or more have events, a start time (`t0`), and a duration (`dt`).

_Signals_ are streams of data from a namespace, like a blood pressure or ECG lead 2 or similar. Signals have a unit of measure, and some number of samples associated with them.

_Samples_ are scalar samples of some value of interest. They are equally-spaced on the open-ended interval [ `t0`, `t0`+`dt`). Their value is specified by their parent signal's unit.

_Events_ are discrete happenings on a given namespaces, like a device alarm or maintenance notice. They are made up of a reporting time and a textual message.