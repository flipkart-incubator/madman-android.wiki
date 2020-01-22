## Overview: 
The **Madman** (Media Ads Manager) enables you to advertise video contents with video ads. 

The library is designed to 

* retrieve ads from VAST-compliant ad servers
* help handle ad playback
* collect and report metrics back to ad servers.


## Why Madman ? 

Madman supports:

* Customisable UI Layer
  * change skip ad UI
  * change learn more UI
  * change "Ad starting in.." UI
  * custom UI layer

* Ad starting countdown timer saying ad starting in 5,4 etc

* Performance Improvements (IMA uses WebView to load ads which is not performant)
  * Initial numbers have shown madman is ~1s faster in loading pre-roll ads

* Change backoff strategy for network layer

* Change AdBreak finder strategy: It is used to determine which ad break to play given the current position of the player.


## Documents: 

* [**High Level Architecture**](https://github.com/flipkart-incubator/madman-android/wiki/High-Level-Architecture)

* [**Low Level Architecture**](https://github.com/flipkart-incubator/madman-android/wiki/Low-Level-Architecture)

* **Component Level**:

  * [Madman](https://github.com/flipkart-incubator/madman-android/wiki/Madman)

  * [AdManager](https://github.com/flipkart-incubator/madman-android/wiki/AdManager)

  * [AdLoader](https://github.com/flipkart-incubator/madman-android/wiki/AdLoader)

  * [AdRenderer](https://github.com/flipkart-incubator/madman-android/wiki/AdRenderer)

  * [Network Layer](https://github.com/flipkart-incubator/madman-android/wiki/Network-Layer)

  * [Parser and Validator](https://github.com/flipkart-incubator/madman-android/wiki/Parser-and-Validator)