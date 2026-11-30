---
title: Sound Zones
description: Sound Zones automatically switches your Android phone's sound profile based on your saved places.
date: 2026-11-30
---

## Features

|                                                                         |    Sound Zones     |
|-------------------------------------------------------------------------|:------------------:|
| Switch between Vibrate and customizable Ring profiles based on location |         ✔         |
| Set a radius and sound profile for each place                           |         ✔         |
| Choose an outside profile and order overlapping places by priority      |         ✔         |
| Choose places on a map, enter coordinates or share a supported map link |         ✔         |
| Pause monitoring from the app or notification                           |         ✔         |
| Respect Silent mode and Do Not Disturb                                  |         ✔         |
| Choose a location update interval                                       |         ✔         |
| English and Romanian; System, Light and Dark themes                     |         ✔         |
| No ads or account required                                              |         ✔         |
| Platform                                                                | Android 9 or newer |

Monitoring requires precise location permission and enabled device location services.
It can continue while the app screen is closed, but does not restart automatically
after a device restart. Open the app and disable and re-enable monitoring to restart it.
Detection may be delayed by location accuracy, battery restrictions or device settings.

## Support

If you have any questions or suggestions about the app, do not hesitate to contact us at support@hasna.ro.

## Information Automatically Collected

The following details supplement our [privacy policy](/privacy-policy/).

| Data or service                           | How it is used                                                                                                                                                                                                                                                                                     |
|:------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Precise device location                   | Used on the device while monitoring to detect entry into and exit from saved places and switch sound profiles, including while the app screen is closed. No location history is maintained.                                                                                                        |
| Saved places and preferences              | Names, coordinates, radii, sound profiles and preferences are stored in private on-device storage. App backup is disabled.                                                                                                                                                                         |
| Google Firebase Analytics and Crashlytics | Release builds send usage events, app and device information, installation identifiers and crash diagnostics to Google. Analytics may derive approximate location from network information such as IP addresses. See [Firebase privacy and security](https://firebase.google.com/support/privacy). |
| OpenStreetMap                             | When you open the map picker, tile requests disclose your IP address and the geographic area viewed to the tile provider. See the [OpenStreetMap Foundation privacy policy](https://osmfoundation.org/wiki/Privacy_Policy). Tiles may be cached locally.                                           |

The app does not intentionally include saved place names, coordinates, shared map
URLs or location-transition events in its telemetry. Flutter error messages are
redacted before reporting. Advertising-ID collection and ad-personalization
signals are disabled. Debug, profile and screenshot builds disable Firebase
telemetry, but opening the map still requests OpenStreetMap tiles.

The map is not loaded during monitoring or manual coordinate entry. External
maps applications and Android location services have their own data processing.
You can stop monitoring with the main switch or notification action.

### Data Retention

Delete saved places, clear app storage or uninstall the app to remove local app
data; these actions do not automatically delete telemetry already processed by
Google. Refer to the third-party services linked above for their data retention
policies. Google states that Firebase Crashlytics retains crash data and
associated identifiers for 90 days before starting removal.
