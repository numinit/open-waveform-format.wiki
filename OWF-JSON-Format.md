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
    "t0": "2015-07-04T12:43:00.123",
    "message": "P.O.S.T. COMPLETE"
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
    "message": "43"
}
```

# Examples #

Here's an example of 1 channel (collecting from "bed 1"), with 1 collecting device ("GEWAVE"), with 1 signal ("ECG LEAD 2"), 1 event reported during collection ("POST OK"), and 1 device alarm ("SPO2 LO 43").

```json
{
    "channels": [
        {
            "id": "BED_42",
            "namespaces": [
                {
                    "id": "GEWAVE",
                    "t0": "2015-06-04T16:59:04.3018100",
                    "dt": 3000,
                    "signals": [
                        {
                            "id": "ECG_LEAD_2",
                            "units": "mV",
                            "data": [
                                "-Infinity",
                                "-3.0",
                                "-2.0",
                                "-1.0",
                                "0.0",
                                "NaN",
                                "0.0",
                                "1.0",
                                "2.0",
                                "3.0",
                                "Infinity"
                            ]
                        }
                    ],
                    "events": [
                        {
                            "t0": "2015-06-04T16:59:04.3018350",
                            "message": "POST OK"
                        }
                    ],
                    "alarms": [
                        {
                            "t0": "2015-06-04T11:59:04.3018450",
                            "dt": 5000.12345,
                            "level": 0,
                            "volume": 255,
                            "type": "SPO2 LO",
                            "message": "43"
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
            "id": "BED_42",
            "namespaces": [
                {
                    "id": "GEWAVE",
                    "t0": "2015-06-04T17:05:53.2608660",
                    "dt": 1000.12345,
                    "signals": [
                        {
                            "id": "ECG_LEAD_2",
                            "units": "mV",
                            "data": [
                                "-Infinity",
                                "-3.0",
                                "-2.0",
                                "-1.0",
                                "0.0",
                                "NaN",
                                "0.0",
                                "1.0",
                                "2.0",
                                "3.0",
                                "Infinity"
                            ]
                        },
                        {
                            "id": "HR_SENSOR",
                            "units": "bpm",
                            "data": [
                                "80",
                                "82",
                                "83",
                                "81",
                                "80",
                                "0",
                                "0"
                            ]
                        }
                    ],
                    "events": [
                        {
                            "t0": "2015-06-04T17:05:53.2608900",
                            "message": "POST OK"
                        },
                        {
                            "t0": "2015-06-04T17:05:53.2608950",
                            "message": "PING"
                        }
                    ],
                    "alarms": [
                        {
                            "t0": "2015-06-04T11:59:04.3018450",
                            "dt": 2000.12345,
                            "level": 0,
                            "volume": 255,
                            "type": "SPO2 LO",
                            "message": "43"
                        },
                        {
                            "t0": "2015-06-04T12:05:53.2609050",
                            "dt": 3000.12345,
                            "level": 255,
                            "volume": 255,
                            "type": "ASYSTOLE",
                            "message": ""
                        }
                    ]
                },
                {
                    "id": "DRAGER_VENT",
                    "t0": "2015-06-04T17:05:53.2609110",
                    "dt": 4000.12345,
                    "signals": [],
                    "events": [
                        {
                            "t0": "2015-06-04T17:05:53.2609150",
                            "message": "POWER_GOOD"
                        },
                        {
                            "t0": "2015-06-04T17:05:53.2609200",
                            "message": "PING"
                        }
                    ],
                    "alarms": []
                }
            ]
        },
        {
            "id": "BED_43",
            "namespaces": [
                {
                    "id": "DRAGER_VENT",
                    "t0": "2015-07-04T12:43:00.123",
                    "dt": 5000.12345,
                    "signals": [],
                    "events": [
                        {
                            "t0": "2015-07-04T12:43:03",
                            "message": "VENT PHONE HOME"
                        },
                        {
                            "t0": "2015-07-04T12:44:03",
                            "message": "POWER GOOD"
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
                    "dt": 6000.12345,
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
                            "t0": "2015-07-04T12:44:03",
                            "message": "{\"msg\" : \"ping\"}"
                        }
                    ],
                    "alarms": []
                },
                {
                    "id": "Pressure Sensor",
                    "t0": "2015-07-04T12:1:00.123",
                    "dt": 7000.12345,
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