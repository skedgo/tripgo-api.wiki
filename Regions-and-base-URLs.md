> What is the base URL of the API? What, wait... why does it depend on the region?

The way the TripGo API currently works, the base URL for everything except the `regions.json` endpoint depends on the region: 

- 1. Hit `https://tripgo.skedgo.com/satapp/regions.json`
- 2. Find the region you’re interested in, e.g., `UK_London`
- 3. Then use a URL from that regions `urls` as the base URL for all subsequent calls: e.g., `https://hadron-uk-london.tripgo.skedgo.com/satapp/routing.json`

The reason for this is that we have a few servers around the globe, but not every server has every region, and if there’s an error connecting to one server, the clients can switch to the next. (If you want to be fancy, you could also ping each server and directly send requests to the server that's responding the fastest.)

We are currently considering to do that work server-side to make the API easier to use by just having a single base URL for all calls for all regions.