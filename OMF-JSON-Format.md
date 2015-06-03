# MIME type #
`application/x-omf+JSON`

# Layout #

The top-level of the JSON encoding of the OMF looks like:

```json
{
    "channels": [ ... ] // collection of channel objects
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
					"dt": 3000,
					"signals": [
						{
							"id": "ECG_LEAD_2",
							"units": "mV",
							"data": [ 0.5, 0.5, 2, 6, -2, -0.5, 4, 1, 0.4]
						}
					],
					"events": [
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