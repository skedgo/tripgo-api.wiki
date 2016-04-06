> What are the cell IDs in the `locations.json` endpoint?

The way map regions are specified takes a bit of getting used to but it's worth it, as it allows caching results on the client, while frequently calling this endpoint to make sure the local data is update without requiring a lot of data overhead (and having most of the logic on the server). This works by splitting the world into individual cells which get an identifier which represents the south-west corner as `$(lat*cellsPerDegree)#$(lng*cellsPerDegree)`.


> Got it. And `cellIDHashCodes`?

You typically call `locations.json` with the cell IDs, but if you want to cache this information on the client, then, later, you'll want to use `cellIDHashCodes` as the input. Here you, again, send the cell IDs but this time with the hash codes for each cell from the previous output. You'll then only get content for cells if their content changed.

---

## Example

Let's say, you want the minor stops around CBD of Sydney, Australia. You'll first request:

	{
	  "region": "AU_NSW_Sydney",
	  "level": 2,
	  "cellIDs": [
	    "-2540#11339",
	    "-2540#11340",
	    "-2540#11341",
	    "-2541#11339",
	    "-2541#11340",
	    "-2541#11341",
	    "-2542#11339",
	    "-2542#11340",
	    "-2542#11341"
	  ]
	}

You'll then get results:

    {
      "groups": [
        {
          "hashCode": 690784261,
          "key": "-2540#11339",
          "stops": [...]
        },
        {
          "hashCode": -1940969928,
          "key": "-2540#11340",
          "stops": [...]
        }
      ]
    }

You can then cache these and later on request again for changes by supplying `cellIDHashCodes`:

	{
	  "region": "AU_NSW_Sydney",
	  "level": 2,
	  "cellIDHashCodes": {
	    "-2540#11339": 690784261,
	    "-2540#11340": -1940969928
	  }
	}

Which will then only return any groups that have changed. If nothing changed, you'll just get back:

    {
      "groups": []
    }

---

**Note**: You can do the same thing for the major stations of level 1. In that case the cell ID is typically the code of the region itself:

	{
	  "region": "AU_NSW_Sydney",
	  "cellIDHashCodes": {
	    "AU_NSW_Sydney": 1096794422
	  }
	}