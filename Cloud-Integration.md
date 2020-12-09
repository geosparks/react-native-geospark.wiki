# Cloud Integration (React Native)

# Creating Users

-----

Once the SDK is initialized, we need to *create* or *get a user* to
start the tracking and use other methods. Every user created will have a
unique GeoSpark identifier which will be used later to login and access
developer APIs. We can call it as GeoSpark userId.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.createUser("Description", success => {
 // do something on success    
},
error => {
// do something on error
});
```

</div>

</div>

The option *user description* can be used to update your user
information such as name, address or add an existing user ID. Make sure
the information is encrypted if you are planning to save personal user
information like email or phone number.

You can always set or update user descriptions later using the below
code.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.setDescription("SET USER DESCRIPTION HERE");
```

</div>

</div>

If you already have a GeoSpark userID which you would like to reuse
instead of creating a new user, use the below to get user session.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.getUser("USER-ID", success => {
// do something on success    
},
error => {
// do something on error
});
```

</div>

</div>

Related guides:

  - <span class="underline">[Best practices for setting user
    description](http://motion.dev)</span>

  - <span class="underline">[How to add meta-data information for a
    user](http://motion.dev)</span>

  - <span class="underline">[How to toggle user events and listeners for
    locations, trips, geofences and moving
    geofences](http://motion.dev)</span>

# Location Tracking

-----

Once the tracking mode is configured, use the below code to start
tracking.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.startTracking(TrackingMode);
```

</div>

</div>

You may see a delay if the user's device is in low power mode or has
connectivity issues.

To stop the tracking use the below method.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeContent panelContent pdl">

``` java
GeoSpark.stopTracking();
```

</div>

</div>

# Location Publisher

-----

Location update payload objects published to the backend server are as
below:

<div class="table-wrap">

|                       |            |                                                  |
| --------------------- | ---------- | ------------------------------------------------ |
| **Key**               | **Type**   | **Description **                                 |
| `latitude`            | `Float`    | Geographic coordinate north-south                |
| `longitude`           | `Float`    | Geographic coordinate west-east                  |
| `course`              | `Float`    | Direction heading in relation to north           |
| `speed`               | `Float`    | Speed in kilometers per hour (only in motion)    |
| `altitude`            | `Float`    | Height above the sea level in meters             |
| `horizontal_accuracy` | `Float`    | Horizontal accuracy of the coordinates           |
| `vertical_accuracy`   | `Float`    | Vertical accuracy of the coordinates             |
| `activity`            | `String`   | Is the user moving or did they stop?             |
| `recorded_at`         | `Datetime` | Location recorded at timestamp in UTC            |
| `tz_offset`           | `String`   | Location recorded at timezone                    |
| `user_id`             | `String`   | Unique user ID                                   |
| `location_id`         | `String`   | Unique object ID                                 |
| `app_id`              | `String`   | Project ID                                       |
| `app_context`         | `String`   | Application state                                |
| `gps_status`          | `Boolean`  | Is GPS tracking enabled?                         |
| `tracking_mode`       | `String`   | Tracking mode that the location was collected at |
| `location_permission` | `Boolean`  | Is location permission enabled?                  |
| `network_status`      | `Boolean`  | Is internet connection enabled?                  |
| `battery_remaining`   | `Int`      | Remaining battery in percentage                  |
| `battery_saver`       | `Boolean`  | Is battery saver mode enabled?                   |
| `battery_status`      | `String`   | Is battery charging?                             |
| `os_version`          | `Float`    | Current version of the operating system          |
| `device_manufacturer` | `String`   | Device manufacturer name                         |
| `device_model`        | `String`   | Mobile device model                              |

</div>

# Next Steps

-----

  - Explore SDK Methods

  - API References
