# `application/x-omf+JSON for OMF #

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