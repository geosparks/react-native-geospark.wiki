# Listeners

Now that the location tracking is set up, you can subscribe to locations
and events and use the data locally on your device or send it directly
to your own backend server.

To do that, you need to set the location and event listener to `true`
using the below method. By default the status will set `false` and needs
to be set `true` in order to stream the location and events updates to
the same device or other devices.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.toggleListener(locations, events, success => {
 // do something on success    
},
error => {
// do something on error
});
```

</div>

</div>

You can also get the current status of listeners with the below method.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.getListenerStatus(success => {
// do something on success    
},
error => {
// do something on error
});
```

</div>

</div>

# Subscribe Location and Trip Status

Now that you have enabled the location listener, use the below method to
subscribe to your own or other user's location updates and events. 

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
//subscribe to own location updates
GeoSpark.subscribeLocation();

//subscribe to other user's location updates
GeoSpark.subscribeUserLocation("GeoSpark User ID");

//subscribe to trip status
GeoSpark.subscribeTripStatus("GeoSpark Trip ID");
```

</div>

</div>

To listen to location updates

**Android**

You only need to call these methods once, as these settings will be
persisted across App sessions.

To listen for location updates, you can add event listeners:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.startListener('location', (result) => {   
 // do something with location
});
```

</div>

</div>

To listen for location received updates, you can add event listeners:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.startListener('location_received', (result) => {   
 // do something with location
});
```

</div>

</div>

To listen for trip status updates, you can add event listeners:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.startListener('trip_status', (result) => {   
 // do something with trip_status
});
```

</div>

</div>

To listen for error updates, you can add event listeners:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.startListener('error', (result) => {   
 // do something with error
});
```

</div>

</div>

Add event listeners outside of your component lifecycle (e.g., outside
of `componentDidMount`) if you want them to work when the app is in the
background.

You can also remove event listeners:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
//Stop location updates
GeoSpark.stopListener('location'); 

//Stop location received updates
GeoSpark.stopListener('location_received');  

//Stop trip updates
GeoSpark.stopListener('trip_status');  

//Stop error updates
GeoSpark.stopListener('error');  
```

</div>

</div>

**iOS**

To listen to location updates create a class that implements
GeoSparkDelegate and then call `GeoSpark.delegate`.

Set yourGeoSparkDelegate in a code path that will be initialized and
executed in the background. For example, make your AppDelegate implement
GeoSparkDelegate, not a ViewController. AppDelegate will be initialized
in the background, whereas a ViewController may not
be.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
(BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // Override point for customization after application launch.
    [GeoSpark setDelegate:self];
    return YES;
}
- (void)didUpdateLocation:(GeoSparkLocation *)location{
    //receive own location updates here
    //do something with location data using location
}
- (void)didReceiveEvents:(GeoSparkEvents *)events{
    //receive  user's events updates here
}
- (void)didReceiveUserLocation:(GeoSparkLocationReceived *)location{
    //receive other user's location updates here
}
- (void)didReceiveTripStatus:(TripStatusListener *)tripStatus{
    //do something with trip status data
}
```

</div>

</div>

To stop receiving location updates, use the below method.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
//unsubscribe to own location updates
GeoSpark.unSubscribeLocation();

//unsubscribe to other user's location updates
GeoSpark.unSubscribeUserLocation("GeoSpark User ID");

//unsubscribe to trip status
GeoSpark.unSubscribeTripStatus("GeoSpark Trip ID");
```

</div>

</div>

You should set the location and event listener to `false` if you do not
need to stream the user location.

# Toggle Event Flags

To listen to events on the server-side, you should enable events for the
user using the method
below.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.toggleEvents(geofence, trip, location, movingGeofence, success => {
// do something on success  
},
error => {
// do something on error
});
```

</div>

</div>

# Trips

Use the below code to create a trip directly from the SDK. Set
**Boolean** value `true` to create offline trip and `false` to create
online trip.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.createTrip(offline, success => {
// do something on success  
},
error => {
// do something on error
});
```

</div>

</div>

To get the active trips. Set **Boolean** value `true` to get offline
trips and `false` to get online trips.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.activeTrips(offline, success => {
// do something on success
},
error => {
// do something on error
});
```

</div>

</div>

Use the below code to start the trip with the previously created trip
id.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.startTrip("GEOSPARK-TRIP-ID", "GEOSPARK-TRIP-DESCRIPTION", success => {
// do something on success
},
error => {
// do something on error
});
```

</div>

</div>

Use the below code to pause the trip with the previously started trip
id.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.pauseTrip("GEOSPARK-TRIP-ID", success => {
// do something on success
},
error => {
// do something on error
});
```

</div>

</div>

To resume the trip.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.resumeTrip("GEOSPARK-TRIP-ID", success => {
// do something on success
},
error => {
// do something on error
});
```

</div>

</div>

To stop the trip.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.stopTrip("GEOSPARK-TRIP-ID", success => {
// do something on success
},
error => {
// do something on error
});
```

</div>

</div>
