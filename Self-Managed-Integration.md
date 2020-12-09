Once the SDK is initialized, you can start tracking locations and use
the data locally on your device or send it directly to your own backend
server.

# Location Tracking

Once the tracking mode is configured, use the below code to start
tracking.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.startSelfTracking(trackingMode);
```

</div>

</div>

You may see a delay if the user's device is in low power mode or has
connectivity issues.

To listen to location updates


**Android**

You only need to call these methods once, as these settings will be
persisted across App sessions.

To listen for location updates, you can add event listeners:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.startListener('location', (result) => {   
 // do something with result.location, result.user, result.activity
});
```

</div>

</div>

Add event listeners outside of your component lifecycle (e.g., outside
of `componentDidMount`) if you want them to work when the app is in the
background.

**iOS**

To listen to location updates create a class that implements
GeoSparkDelegate and then call `GeoSpark.delegate`. Set your
GeoSparkDelegate in a code path that will be initialized and executed in
the background. For example, make your AppDelegate implement
GeoSparkDelegate, not a ViewController. AppDelegate will be initialized
in the background, whereas a ViewController may not
be.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // Override point for customization after application launch.
    [GeoSpark setDelegate:self];
    return YES;
}
- (void)didUpdateLocation:(GeoSparkLocation *)location{
     //receive own location updates here
    //do something with location data using location
}
```

</div>

</div>

You can also remove event listeners:

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.stopListener('location');  
```

</div>

</div>

To stop the tracking use the below method.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.stopSelfTracking();
```

</div>

</div>

# Location Tracker

Location update payload objects that you can receive with the location
tracker:

<div class="table-wrap">

|                       |            |                                               |
| --------------------- | ---------- | --------------------------------------------- |
| **Key**               | **Type**   | **Description **                              |
| `latitude`            | `Float`    | Geographic coordinate north-south             |
| `longitude`           | `Float`    | Geographic coordinate west-east               |
| `speed`               | `Float`    | Speed in kilometers per hour (only in motion) |
| `altitude`            | `Float`    | Height above the sea level in meters          |
| `horizontal_accuracy` | `Float`    | Horizontal accuracy of the coordinates        |
| `vertical_accuracy`   | `Float`    | Vertical accuracy of the coordinates          |
| `activity`            | `String`   | Is the user moving or did they stop?          |
| `recorded_at`         | `Datetime` | Location recorded at timestamp in UTC         |
| `tz_offset`           | `String`   | Location recorded at timezone                 |

</div>
