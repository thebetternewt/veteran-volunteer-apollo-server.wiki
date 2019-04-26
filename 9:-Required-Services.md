# Required services

- [Redis](https://redis.io/)
  - Recommended to [setup with Heroku hosting](https://elements.heroku.com/addons/heroku-redis).
  - Used for caching session tokens, email verification tokens, etc.
- [ArcGIS API](https://developers.arcgis.com/documentation/core-concepts/rest-api/)
  - Used for geospatial searches.
  - Can be used to calculating drive times and other geospatial-related queries.
  - Much more affordable than [Google Places API](https://developers.google.com/places/web-service/intro). _However, Google's API may provide better results for the application's use case if funding is available._