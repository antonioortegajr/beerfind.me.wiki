The source for this service is currently supplied entirely from untapped. This is crowd sourced data and is not perfect. It does depend on actual users entering both the beer and the location in the check in. This is all supplied via the untapped API. Docs here: https://untappd.com/api/docs

The data is refreshed every half hour at this point, but this may change. Especially if a city has hundreds of checkins an hour. Limit per call is a max of 25 so multiple calls for a large city may be needed. The max radius is also 25. So 25 miles form the specified lat and long.


New data sources have been scarce. One option would be to have breweries, bars, tap houses auto submit to untapped when a beer is changed on their tap list. This would require some kind of tap list plugin or something and likely an API key of their own.

Alternatively this plug in could send that data to me. I can then aggregate with the untapped data. This would be an whole other build.