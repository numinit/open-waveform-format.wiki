# MIME type #
`application/x-owf+json`

# Notes #

* All timestamps are in [[RFC3339|https://www.ietf.org/rfc/rfc3339.txt]] format.
  * Note that how we store time in JSON is different than how we store time in the binary format, since there can be an arbitrary number of decimal places in the RFC3339 format.
  * Likewise, durations in the JSON format are simply millisecond-precision values that can be interpreted as numbers to give fractional durations. If you need more precision from the JSON format, extend your timestamp out to fill more decimal places and use the duration's decimal component.

* Keys for empty arrays can be omitted.

# Layout #

The top-level of the JSON encoding of the OWF looks like a collection of channel objects:

```json
{
    "channels": [ ... ]
}
```

## Channel Objects ##
Each channel object is the relevant data collected about a particular data source (patient, bed, etc.). It contains the ID and namespaces objects, in the form:

```json
{
  "id": "name of channel",
  "namespaces": [ ... ]
}
```

## Namespace Objects ##
The namespace objects for a channel typically correspond to a single data acquisition device. The object contains the namespace ID, the starting time `t0` of the captured data, the duration in milliseconds of data capture `dt`, the event objects (if any) which occurred during that interval, and the signal objects (if any) collected during that interval. Namespace objects are of the form:

```json
{
    "id": "GEWAVE",
    "t0": "2015-07-04T12:43:00.123",
    "dt": 3000.0,
    "signals": [ ... ],
    "events": [ ... ],
    "alarms": [ ... ]
}
```

## Signal Objects ##
Signal objects contain the signal id, the unit of measure, and an array of scalar samples for the signal. Units of measure are as defined by [[The Unified Code For Units Of Measure|http://unitsofmeasure.org/ucum.html#section-Base-Units]].

Samples in the `data` field are decimal numbers encoded as strings. Special-case floating point values are defined to be:
* `"NaN"` for not-a-numbers
* `"Infinity"` for device over-range
* `"-Infinity"` for device under-range

Signal objects are of the form:

```json
{
    "id": "ECG_LEAD_2",
    "units": "mV",
    "data": [ "0.5", "0.5", "2", "6", "-2", "-0.5", "4", "1", "0.4"]
}
```

## Event Objects ##

Event objects are used to signal reported events during the namespace's duration, such as a diagnostic message. They contain the time of the event and a free-text explanation of the event. Event objects are of the form:

```json
{
    "time": "2015-07-04T12:43:00.123",
    "data": "P.O.S.T. COMPLETE"
}
```

## Alarm Objects ##

Alarm objects are used to signal reported alarms from a device. They contain the time of the alarm, a duration, an integer level, an integer volume (how "loud" the alarm is within the alarm's level), a free-text type, and a free-text explanation of the alarm. Alarm objects are of the form:

```json
{
    "t0": "2015-07-05T12:43:00.123",
    "dt": 3000.0,
    "level": 0,
    "volume": 255,
    "type": "SPO2 LO",
    "data": "43"
}
```

# Examples #

Here's an example of 1 channel (collecting from "bed 1"), with 1 collecting device ("GEWAVE"), with 1 signal ("ECG LEAD 2"), and 1 event reported during collection ("SPO2 LO 43").

```json
{
    "channels": [
        {    
            "id": "bed 1",
            "namespaces": [
                {
                    "id": "GEWAVE",
                    "t0": "2015-07-04T12:43:00.123",
                    "dt": 3000.0,
                    "signals": [
                        {
                            "id": "ECG_LEAD_2",
                            "units": "mV",
                            "data": [ "0.5", "0.5", "2", "6", "-2", "-0.5", "4", "1", "0.4"]
                        }
                    ],
                    "events": [],
                    "alarms": [
                        {
                            "time": "2015-07-04T12:43:00.123",
                            "data": "SPO2 LO 43"
                        }
                    ]
                }
            ]
        }
    ]
}
```

A more interesting example has 2 beds, each with one device, and a hall monitoring raspberry pi for a research project of some sort or another.

Notice that signals or events may have length 0, and also that the clever researchers have decided they can stick JSON into the event data field.

```json
{
    "channels": [
        {
            "id": "bed 1",
            "namespaces": [
                {
                    "id": "GEWAVE",
                    "t0": "2015-07-04T12:43:00.123",
                    "dt": 3000,
                    "signals": [
                        {
                            "id": "ECG_LEAD_2",
                            "units": "mV",
                            "data": [
                                "0.5",
                                "0.5",
                                "2",
                                "6",
                                "-2",
                                "-0.5",
                                "4",
                                "1",
                                "0.4"
                            ]
                        }
                    ],
                    "events": [],
                    "alarms": [
                        {
                            "time": "2015-07-04T12:43:00.123",
                            "data": "SPO2 LO 43"
                        },
                        {
                            "time": "2015-07-04T12:43:30",
                            "data": "ASYSTOLE"
                        }
                    ]
                }
            ]
        },
        {
            "id": "bed 2",
            "namespaces": [
                {
                    "id": "DRAGER_VENT",
                    "t0": "2015-07-04T12:43:00.123",
                    "dt": 0,
                    "signals": [],
                    "events": [
                        {
                            "time": "2015-07-04T12:43:03",
                            "data": "VENT PHONE HOME"
                        },
                        {
                            "time": "2015-07-04T12:44:03",
                            "data": "POWER GOOD"
                        }
                    ],
                    "alarms": []
                }
            ]
        },
        {
            "id": "RICE_RESEARCH_RPI_2",
            "namespaces": [
                {
                    "id": "Audio Sensor",
                    "t0": "2015-07-04T12:42:00.123",
                    "dt": 100,
                    "signals": [
                        {
                            "id": "left_channel",
                            "units": "dB",
                            "data": [
                                "-20.5",
                                "-18.5",
                                "-3.2",
                                "-14"
                            ]
                        },
                        {
                            "id": "right_channel",
                            "units": "dB",
                            "data": [
                                "-20.5",
                                "-18.5",
                                "-3.2",
                                "-14"
                            ]
                        }
                    ],
                    "events": [
                        {
                            "time": "2015-07-04T12:44:03",
                            "data": "{ \"msg\" : \"ping\"}"
                        }
                    ],
                    "alarms": []
                },
                {
                    "id": "Pressure Sensor",
                    "t0": "2015-07-04T12:1:00.123",
                    "dt": 2000,
                    "signals": [
                        {
                            "id": "pressure",
                            "units": "pa",
                            "data": [
                                "20.5"
                            ]
                        }
                    ],
                    "events": [],
                    "alarms": []
                }
            ]
        }
    ]
}
```