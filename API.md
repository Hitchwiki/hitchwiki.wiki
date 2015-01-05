# Hitchwiki API

### MW API
Hitchwiki works trough MediaWiki API so reading [their documentation](https://www.mediawiki.org/wiki/API:Main_page) first helps a lot.
* End point: `http://hitchwiki.org/en/api.php`
* [API Sandbox](https://www.mediawiki.org/wiki/Extension:ApiSandbox): [http://hitchwiki.org/en/Special:ApiSandbox](http://hitchwiki.org/en/Special:ApiSandbox)

### Ask API
Most of the contents are structured with [Semantic Mediawiki](https://www.semantic-mediawiki.org/) so we also have their “[Ask API](http://semantic-mediawiki.org/wiki/Ask_API)” in use, which uses [Semantic search](https://semantic-mediawiki.org/wiki/Help:Semantic_search) features.
* End point: `http://hitchwiki.org/en/api.php?action=ask&query=`
* Query builder form: [http://hitchwiki.org/en/Special:Ask](http://hitchwiki.org/en/Special:Ask)

### Authenticate
* [oAuth 1.0a](https://www.mediawiki.org/wiki/OAuth/For_Developers) with [MW oAuth extension](https://www.mediawiki.org/wiki/Extension:OAuth)

# Development API
Use `.dev` instead of `.org` to use same end points with your local development environment.

# Examples

#### Bounding box
```
http://hitchwiki.dev/en/api.php?action=hwmapapi&SWlat=-45&SWlon=-183&NElat=82&NElon=323&format=json
```

Gives you spots, cities and countries with article ID, category, location and [hitchability](#hitchability) rating of the spot (0-5). 

Result example:
```json
{
    "query": {
        "spots": [{
            "id": "16",
            "location": ["-30.6143", "24.9609"],
            "category": "Spots",
            "average_rating": "4"
        }, {
            "id": "17",
            "location": ["37.0069", "105.117"],
            "category": "Spots",
            "average_rating": "3"
        }]
    }
}
```

You might find [boundingbox tool](http://boundingbox.klokantech.com/) useful.

#### Place
* _To be documented_


# Hitchability
* 0 - no rating
* 1 - very-good
* 2 - good
* 3 - average
* 4 - bad
* 5 - senseless