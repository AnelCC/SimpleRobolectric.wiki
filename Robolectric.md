**Why used Robolectric?**

Android testing framework.
* Instrumentation testing runner 
Slow 
* Building, deploying and launching app
* Depend on emulator or device
* Integration tests.
Run directly from IDE
TDD
Handles inflation of view and resource loading.
* Active development community 
* Significant change and improves 
Gradle/Maven support

How do we use Roboelectic?
Activity Lifecycle
* Respect it!
  * Cannot create create()
* Inner  TestActivities must be public for Robolectric.buildActivity to work.
