# HTML Moment public API
Whenever you launch an HTML moment the backend will inject an API that will allow you to retrieve useful information such as event ID, user ID, authentication token etc - information that is unique for this particular moment or event and can be used for accessing other APIs in the Stagecast platform. 

All functions are wrapped in a namespace called stagecast. 

See documentation of the Stagecast object [here](https://github.com/stagecast/LiveHacks-api/blob/master/html-moments/README.md).

# Stagecast API
If you have the _token_ as retrieved from the above API is is possible to invoke further methods in the Stagecast API which can be found at [http://stagecast.se/api/docs](https://stagecast.se/api/docs). 

In particularly useful for HTML view moments is perhaps the [Websocket API](https://stagecast.se/api/docs#section1.6) that can be used to, in real-time, send messages between clients in a moment or the various methods for persisting _moment state_ - like [Get global moment state](http://stagecast.se/api/docs#section2.5), [Get user moment state](http://stagecast.se/api/docs#section2.6), 
[Modify user moment state](http://stagecast.se/api/docs#section2.7) and 
[Subscribe to state changes](http://stagecast.se/api/docs#section2.8) 
