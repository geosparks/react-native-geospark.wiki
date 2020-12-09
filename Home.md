# Quickstart (React Native)

The GeoSpark React Native SDK makes it quick and easy to build a
location tracker for your React Native app. We provide powerful and
customizable tracking modes and features that can be used to collect
your users location updates.

# **Install the module**

-----

In your project directory, install from npm, and then link it.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
$ npm install react-native-geospark --save
$ react-native link react-native-geospark
```

</div>

</div>

# **Installation**

-----

**iOS**

Install using Cocoapods, open `podfile` and add SDK to file.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
pod 'GeoSpark'
```

</div>

</div>

Once you have updated your `podfile`, **** run `pod install` in your
terminal.

**Configure project**

To configure the location services, add following entries to the
**Info.plist** file.

![](attachments/1047134220/1047134239.png)

Then, in your project settings, go to `Capabilities > Background Modes`
and turn on background fetch, location updates, remote-notifications.

![](attachments/1047134220/1047298053.png)

Then, go to Build Settings in the project targets and change 'Always
Embed Swift Standard Libraries' to 'Yes'.

**Manual Linking**

1.  Open the iOS module files, located inside
    `node_modules/react-native-geospark/ios/`.

2.  Open the app workspace file `(AppName.xcworkspace)` in Xcode.

3.  Move the `RNGeoSpark.h` and `RNGeoSpark.m` files to your project.
    When shown a popup window, select Create groups.

**Android**

Install the SDK to your project via `Gradle` in Android Studio, add the
dependencies below in your `app build.gradle` file.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` groovy
dependencies {
 implementation 'com.geospark.android:geospark:3.0.4'
}
```

</div>

</div>

# **Initialize SDK**

-----

Import the module in `App.js` file

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
import GeoSpark from 'react-native-geospark'; 
```

</div>

</div>

**Android**

Initialize the SDK with your `publishable key`.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
//In onCreate method of your Application class include the code below.
public class MainApplication extends Application implements ReactApplication {
  @Override   
  public void onCreate() {        
    super.onCreate();        
    SoLoader.init(this, /* native exopackage */ false);     
    GeoSpark.initialize(this, "PUBLISH_KEY");   
  }
};    
```

</div>

</div>

**iOS**

Import GeoSpark into your `AppDelegate` file.

**Swift**

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
import GeoSpark
```

</div>

</div>

**Objective-C**

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
#import <GeoSpark/GeoSpark.h>
```

</div>

</div>

Initialize the SDK in your `AppDelegate` class before calling any other
GeoSpark methods under this
`application:didFinishLaunchingWithOptions:`

**Swift**

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {    
GeoSpark.intialize("PUBLISHABLEKEY")        
return true
}
```

</div>

</div>

**Objective-C**

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {    
   [GeoSpark intialize:@"PUBLISHABLEKEY"];    
    return YES;
}
```

</div>

</div>

# **Request Location Permission**

-----

Get location permission from the App user on the device. Also check if
the user has turned on location services for the device. In addition,
get motion permission for iOS.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
// Call this method to check Location Permission for Android & iOS
GeoSpark.checkLocationPermission( status => {    
// do something with status
});

​// Call this method to request Location Permission for Android & iOS
GeoSpark.requestLocationPermission();
```

</div>

</div>

**Android**

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
// Call this method to check Location services for Android
GeoSpark.checkLocationServices( status => {    
// do something with status
}); 
​// Call this method to request Location services for Android
GeoSpark.requestLocationServices();
```

</div>

</div>

To start tracking the location above Android 10

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
// Call this method to check background location permission for Android
GeoSpark.checkBackgroundLocationPermission( status => {        
// do something with status
});
// Call this method to request background location Permission for Android
GeoSpark.requestBackgroundLocationPermission();
```

</div>

</div>

# **Tracking Modes**

-----

GeoSpark has three default tracking modes along with a custom version.
They differ based on the frequency of location updates and battery
consumption. The higher the frequency, the higher is the battery
consumption. Android you must use [foreground
service](https://developer.android.com/about/versions/oreo/background-location-limits)
for continuous
tracking.

<div class="table-wrap">

|          |                   |                    |                                |
| -------- | ----------------- | ------------------ | ------------------------------ |
| **Mode** | **Battery usage** | **Updates every ** | **Optimised for/advised for ** |
| Active   | 6% - 12%          | 25 ~ 250 meters    | Ride Hailing / Sharing         |
| Reactive | 3% - 6%           | 50 ~ 500 meters    | On Demand Services             |
| Passive  | 0% - 1%           | 100 ~ 1000 meters  | Social Apps                    |

</div>

Use the tracking modes while you use the startTracking method
`GeoSpark.startTracking` or `GeoSpark.startSelfTracking`

Example:

For reference check our sample app :
<https://github.com/geosparks/geospark-react-native-example>

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
//cloud integration
//active tracking
GeoSpark.startTracking(GeoSpark.TrackingMode.ACTIVE);
// reactive tracking
GeoSpark.startTracking(GeoSpark.TrackingMode.REACTIVE);
// active tracking
GeoSpark.startTracking(GeoSpark.TrackingMode.ACTIVE);


//self-managed integration
//active tracking
GeoSpark.startSelfTracking(GeoSpark.TrackingMode.ACTIVE);
// reactive tracking
GeoSpark.startSelfTracking(GeoSpark.TrackingMode.REACTIVE);
// active tracking
GeoSpark.startSelfTracking(GeoSpark.TrackingMode.ACTIVE);
```

</div>

</div>

The SDK also allows you define a custom tracking mode that allows you to
customize and build your own tracking modes.

**Android**

<div class="table-wrap">

| **Type**          | **Unit** | **Unit Range** |
| ----------------- | -------- | -------------- |
| Distance Interval | Meters   | 1m ~ 2500m     |
| Time Interval     | Seconds  | 10s ~ 10800s   |

</div>

**Distance between location updates example code:**

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
//Update location based on distance between locations.
//cloud integration
GeoSpark.startTrackingDistanceInterval("DISTANCE IN METERS", "STATIONARY DURATION IN SECONDS",
                        GeoSpark.DesiredAccuracy.HIGH);

//self-managed integration
GeoSpark.startSelfTrackingDistanceInterval("DISTANCE IN METERS", "STATIONARY DURATION IN SECONDS",
                        GeoSpark.DesiredAccuracy.HIGH);
```

</div>

</div>

**Time between location updates example code:**

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
//Update location based on time interval.
//cloud integration
GeoSpark.startTrackingTimeInterval("INTERVAL IN SECONDS", GeoSpark.DesiredAccuracy.HIGH);

//self-managed integration
GeoSpark.startSelfTrackingTimeInterval("INTERVAL IN SECONDS", GeoSpark.DesiredAccuracy.HIGH);
```

</div>

</div>

**iOS**

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
//cloud integration
GeoSpark.startTrackingCustom(allowBackground,pauseAutomatic,activityType,
                              desiredAccuracy,showBackIndicator,distanceFilter)
//self-managed integration
GeoSpark.startSelfTrackingCustom(allowBackground,pauseAutomatic,activityType,
                              desiredAccuracy,showBackIndicator,distanceFilter)
```

</div>

</div>

Example

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
//cloud integration
GeoSpark.startTrackingCustom(true,true,GeoSpark.ActivityType.FITNESS,
          GeoSpark.DesiredAccuracyIOS.BEST,true,10)
          
//cloud integration
GeoSpark.startSelfTrackingCustom(true,true,GeoSpark.ActivityType.FITNESS,
          GeoSpark.DesiredAccuracyIOS.BEST,true,10)
```

</div>

</div>

Related guides:

  - [<span class="underline">Choosing the right tracking method for
    every use case</span>](http://motion.dev/)

  - [<span class="underline">Tracking Method
    Reference</span>](http://motion.dev/)

# Next Steps

-----

  - **Cloud Integration**  
    Cloud integration is when we manage your data through our servers
    providing you a system of tools and technologies that connects
    various applications and systems for the real-time exchange of
    location data and processes including Insights, Trips, Geofencing
    and Nearby APIs.
    
    
    ”**or”**  

  - **Self-Managed Integration**  
    Self-managed integration is when you manage your data by sending all
    location data back to your server from the SDK directly without
    communicating to our server. This allows you to keep complete
    privacy of your data and manage your security standards.  

<div class="pageSectionHeader">

## Attachments:

</div>

<div class="greybox" data-align="left">

![](images/icons/bullet_blue.gif)
[4.png](attachments/1047134220/1047134239.png) (image/png)  
![](images/icons/bullet_blue.gif)
[3.png](attachments/1047134220/1047298053.png) (image/png)  

</div>
