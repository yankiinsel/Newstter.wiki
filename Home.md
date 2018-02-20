Welcome to the yanki-swe573 wiki!

Here you will find the useful links and documents

The twitter app: https://apps.twitter.com/app/14796673
- Keys

Available places that has trending topics: https://api.twitter.com/1.1/trends/available.json
- Returns woeid
- Example Response:

	{
		"name": "Calgary",
		"placeType": {
			"code": 7,
			"name": "Town"
		},
		"url": "http:\/\/where.yahooapis.com\/v1\/place\/8775",
		"parentid": 23424775,
		"country": "Canada",
		"woeid": 8775,
		"countryCode": "CA"
	},


Trending topics of a place (eg.): https://api.twitter.com/1.1/trends/place.json?id=1
- Uses woeid
- Example Response:

	{
				"name": "#GlobalFoL18",
				"url": "http:\/\/twitter.com\/search?q=%23GlobalFoL18",
				"promoted_content": null,
				"query": "%23GlobalFoL18",
				"tweet_volume": null
			},
			{
				"name": "#UKPunDay",
				"url": "http:\/\/twitter.com\/search?q=%23UKPunDay",
				"promoted_content": null,
				"query": "%23UKPunDay",
				"tweet_volume": 21755
			},
         }

Bing search news api:
https://azure.microsoft.com/en-us/services/cognitive-services/bing-news-search-api/