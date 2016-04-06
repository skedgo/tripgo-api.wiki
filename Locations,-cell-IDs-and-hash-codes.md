> What are the cell IDs in the `locations.json` endpoint?

The way map regions are specified takes a bit of getting used to but it's worth it, as it allows caching results on the client, while frequently calling this endpoint to make sure the local data is update without requiring a lot of data overhead (and having most of the logic on the server). This works by splitting the world into individual cells which get an identifier which represents the south-west corner as `$(lat*cellsPerDegree)#$(lng*cellsPerDegree)`.

Example for cells around the CBD of Sydney, Australia:

	{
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

> Got it. And `cellIDHashCodes`?

You typically call `locations.json` with the cell IDs, but if you want to cache this information on the client, then, later, you'll want to use `cellIDHashCodes` as the input. Here you, again, send the cell IDs but this time with the hash codes for each cell from the previous output. You'll then only get content for cells if their content changed.