This page contains some ideas for the Android application part of the Weather Cam project.

# User stories, func requirements
As a user...

* I want to enter my API key in the login screen to unlock the app.
* I want to add one or more devices, so they can be polled for info.
* I want to activate/deactivate polling of devices so I can add/remove hardware separately.
* I want to easily activate/deactivate the sending and polling of data.
* I want to be able to check the date and values of the last data that was received from the hardware, so I can easily debug errors.

Some functionalities:
* I want to be able to close and reopen the app without unlocking it again.
* I want to be able to reenter my API key if it was incorrect.
* I want to see how much time is left until the next message sending.
* I want to be able to change the frequency of messages.
* I want to be able to preview the data that I would be sending.
* I want to be able to name my devices.

## Open questions:

Should the application also send data when it is in the background? (Ideally yes)


Should the polling of hardware and the sending of data be toggle-able separately? (Maybe)

# Necessary functionalities & permissions

* HTTP requests, serialization (easy, JSON based)
* Camera control
* Geographical location
* Long running tasks (in background?)
* Storing account info, configuration


# Dependencies, links etc

* Jetpack Compose
  * Minimum API level – At the moment its not possible/advised to use Jetpack Compose on any OS below Android 5.0 Lollipop (API 21).
  * At the time this article was written, minimum API 21 is estimated to support 94.1% of all android devices in world.


* Jetpack Datastore to store passwords, config etc
* - no encryption
* Or Jetpack Sharedpreferences:
* - can be encrypted
* - not as good with concurrency
* Retrofit for API access
* - api key
* - security questions, man-in-the-middle attack etc?
* OKHttp
* WorkManager
* - for long-running processes in the background
* - https://developer.android.com/topic/libraries/architecture/workmanager/basics
* Testing UI
* - https://developer.android.com/jetpack/compose/testing
* Settings:
* - https://developer.android.com/jetpack/androidx/releases/preference

# Architecture notes

MVVM, one ViewModel per each screen
- ViewModels return the state for their respective screens in whole, like Redux
- callbacks will refer to ViewModel member functions that will call into the business logic/model

